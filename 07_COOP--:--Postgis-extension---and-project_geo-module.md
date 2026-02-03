[project_geo module](https://github.com/SebastiendOrnano/coop_pg/tree/main/e_project_geo)

With the SQLpage ["map" component](https://sql-page.com/component.sql?component=map), it is possible to visualize geo data directly in a website. You have just to create a table with a longitude and latitude field. But, in a building project, you have to deal with plots of land where buildings  are located. It means that you have to input a series of coordinates. The best way to input the data is to create first a geojson file and to upload it in the COOP database. To achieve this, you have to create a PostGIS extension so you database can store geo data objects such as points, linestrings, polygons. And if you want to export data from you base, the fastest way is to use a PostGIS function to create a geojson file. The project_geo module in COOP allows a user to import-export and visualize geo data.

_Warning : when you re working with geo data, you have to choose  SIRD (projection system). As the most easy way to create geojson data is to work with OpenStreetMap, the SIRD is 4326 ; and when importing data, you have to take care of the order of the longitude and latitude which should be as [long1,lat1] (some app are based on [lat1,long1]!)_

# Step 1. Creating geo data

Draw the polygon in [umap](https://umap.openstreetmap.fr/fr/). Then right click on the polygon -> copy as GeoJson to produce MyPolygon.geojson

# Step 2. Create an extension postgis in the database

Create an extension postgis in postgresql and a table "project_geo" with a postgis polygon_geometry column (depending of the properties of the geojson file, it is often necessary to create more colummns such as posta code or project_id, building_id if you wante to create links between a plot of land and e building ora preoject)

```sql

CREATE EXTENSION  IF NOT EXISTS postgis;

CREATE TABLE IF NOT EXISTS project_geo (
    geo_id serial primary key NOT NULL,
    geo_title text NOT NULL,
    geo_geom geometry NULL,
    geo_description text NULL,
    created_at timestamp without time zone NULL DEFAULT CURRENT_TIMESTAMP
);

```
# Step 3. Importing geo data

**3.1 :** 
create a form to upload the geojson file 

```sql
select 
    'form'                      AS component,
    'geojson data'              AS title,
    'Load data'                 AS validate,
    'geojson_upload.sql'        AS action;
select 
    'geojson_input'               AS name,
    'file'                        AS type,
    'application/geo+json'        AS accept,
    'Geojson'                     AS label,
    'Upload a geojson file'       AS description,
    TRUE                          AS required;

```
**Step3.2 :** 
create geojson_upload.sql (_this example works with a simple geojson polygon file. (see a variant to upload and process 'collection" type geojson files)
```sql
WITH file_content AS (
    SELECT 
        sqlpage.read_file_as_text(sqlpage.uploaded_file_path('geo_data_input'))::jsonb AS geojson
),
insert_data AS (
    INSERT INTO project_geo (project_id,geo_title, geo_description, geo_status,  geo_geom, created_at)
    SELECT
        $project_id::INTEGER,
        COALESCE(geojson->'properties'->>'name', 'Parcelle sans nom'),
        COALESCE(geojson->'properties'->>'description', '---'),
        'active',
        ST_Force3D(ST_SetSRID(ST_GeomFromGeoJSON(geojson->>'geometry'), 4326)),
        CURRENT_TIMESTAMP
    FROM file_content
    RETURNING geo_id)

```

Here below a variant of **Step 4** to process geojson file where 'type' = 'FeatureCollection'. It involves a CTE to process of features and create a row per feature in the database. This example is based on the french [land registry](https://cadastre.data.gouv.fr/datasets). You have to adapt the properties depending on structure of the source file and the columns of your table. For this example, the columns are : geo_id (serial4), geo_title, geo_geom (geometry), geo_description, geo_postal_code, geo_code_land_registry, geo_last_updated, created_at, updated_at.

There is, in France, now a large choice of open data geo sources such as the land registry but also thematic maps from [ANCT](https://www.data.gouv.fr/datasets/quartiers-prioritaires-de-la-politique-de-la-ville-qpv) or [ADEME](https://data.ademe.fr/).

When combining open data sources + open source app such as SQLPage, Postgis, Qgis you ca imagine very fine projects !!

```

WITH file_content AS (
    SELECT
        sqlpage.read_file_as_text(
            sqlpage.uploaded_file_path('geojson_collection_input')
        )::jsonb AS geojson
),
feature_collection AS (
    SELECT geojson
    FROM file_content
    WHERE geojson->>'type' = 'FeatureCollection'
),
features AS (
    SELECT
        to_jsonb(jsonb_array_elements(geojson->'features')::json) AS feature
    FROM feature_collection
),
extracted_features AS (
    SELECT
        (feature->'properties'->>'id')::text AS plot_id_from_file,
        feature->'properties'               AS properties,
        feature->'geometry'                 AS geometry
    FROM features
),

insert_data AS (
    INSERT INTO project_geo (geo_code_land_registry, geo_postal_code, geo_title, geo_description, geo_geom, geo_last_updated)
    SELECT
        COALESCE((properties->>'id'),'00000')::TEXT as geo_code_land_registry,
        COALESCE((properties->>'commune'),'00000') as geo_postal_code,
        COALESCE(
            (properties->>'commune') || ' - ' || (properties->>'id'),
            properties->>'id',
            'Parcelle sans informations'
        ) AS geo_title,
        CONCAT_WS(
            ' / ',
            'Section: ' || COALESCE(properties->>'section', 'NC'),
            'Contenance: ' || COALESCE(properties->>'contenance', '0') || ' m²',
            'Commune: ' || COALESCE(properties->>'commune', 'NC'),
            'Dernière mise à jour: ' || COALESCE(properties->>'updated', 'NC')
        ) AS geo_description,
        ST_SetSRID(
            ST_GeomFromGeoJSON(geometry),
            4326
        ) AS geo_geom,
        COALESCE((properties->>'updated'),'1970-01-01')::DATE as geo_last_updated
    FROM extracted_features
    WHERE NOT EXISTS (
        SELECT 1
        FROM project_geo
        WHERE geo_code_land_registry = extracted_features.geo_id_from_file 
    )
    RETURNING geo_id
);

```

# Step 4. Visualization of geo data

```sql
SELECT 
    'map'                                                AS component,
    'Land plots map'                                     AS title,
    16                                                   AS zoom,
    'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png' AS tile_source;
SELECT 
    polygon_title                       AS title,
    'blue'                              AS color,
    'Land plot localisation'            AS description,
    ST_AsGeoJSON(geo_geom)            AS geojson
    FROM project_geo
    WHERE geo_id=$geo_id::INTEGER;

```

# Step 5. Exporting geo data

**5.1:** Export of geo data (simple feature geojson)

Exporting geo data from a PostGIS database is very easy with two components of SQLpage [http_header](https://sql-page.com/component.sql?component=http%5Fheader) and [json](https://sql-page.com/component.sql?component=json) :+1: 

```
SELECT
    'http_header' AS component,
    format('attachment; filename="geo_id_%s.geojson"', $geo_id) AS "Content-Disposition";

SELECT
    'json' AS component,
    ST_AsGeoJSON(pp.*)::jsonb AS contents
FROM project_geo pp
WHERE pp.geo_id=$geo_id::NTEGER;

/*
-- to select only few properties

SELECT
    'json' AS component,
    (
      SELECT json_build_object(
        'type', 'Feature',
        'geometry', ST_AsGeoJSON(geo_geom)::jsonb,
        'properties', jsonb_build_object(
          'geo_id', geo_id,
          'project_id', project_id,
          'geo_title', geo_title,
          'geo_description', geo_description,
          'building_id', building_id,
          'geo_code_postal', geo_code_postal,
          'geo_code_land_registry', geo_code_land_registry,
          'geo_code_insee', geo_code_insee
        )
      )
      FROM project_geo
      WHERE geo_id=$geo_id::NTEGER
    ) AS contents;

*/
```
**5.2:** Export of geo data ("FeatureCollection" type geojson)

```
SELECT
    'http_header' AS component,
    format('attachment; filename="project_id_%s.geojson"', $project_id) AS "Content-Disposition";

-- to select alls columns as properties

SELECT
   'json' AS component,
  jsonb_build_object(
    'type', 'FeatureCollection',
    'features', jsonb_agg(ST_AsGeoJSON(pp.*)::jsonb)
  )::text AS contents
FROM project_geo pp
WHERE pp.project_id = $project_id::integer;
```