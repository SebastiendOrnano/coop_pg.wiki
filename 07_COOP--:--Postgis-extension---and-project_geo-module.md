testI wanted to add a land plot module in my app [COOP](https://github.com/SebastiendOrnano/coop_pg/wiki) to visualize the limits of the plot where a building is located. That means a map showing a polygon. But the PostGIS example in the SQLpage doc shows only  how to work with points. I thought it will be difficult (_at least, for me, as I am new to PostGIS and still a beginner with SQL_) to introduce the data of polygons. But no. I am truly impressed by the duo SQLpage + PostGIS. It is amazing what you can do, easily, when working with spatial data when combining those two !

**Step 1 :** 
I draw the polygon in [umap](https://umap.openstreetmap.fr/fr/). Then right click on the polygon -> copy as GeoJson to produce MyPolygon.geojson

**Step 2 :** 
Create an extension postgis in postgresql and a table "polygons"
```sql

CREATE EXTENSION  IF NOT EXISTS postgis;

-- Create a table with a postgis polygon_geometry column
CREATE TABLE IF NOT EXISTS polygons (
    polygon_id serial primary key NOT NULL,
    polygon_title text NOT NULL,
    polygon_geom geometry NULL,
    polygon_description text NULL,
    created_at timestamp without time zone NULL DEFAULT CURRENT_TIMESTAMP
);

```

**Step 3 :** 
create polygons_form.sql _(I used the example of csv file upload from the SQLpage doc about the form component. I thought first that the file upload was limited to csv file but as far it is a text file with a structure, you can work with any type of file. I tested with a GeoJson file, but the process could , probably, be adapted to other formats such as KML, GPSX..._)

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
**Step 4 :** 
create geojson_upload.sql (_this example works with a simple geojson polygon file. It should be possible to code a more sophisticate process to deal with multiple polygons or to extract data from KML or GPSX files_)
```sql
WITH file_content AS (
    SELECT 
        sqlpage.read_file_as_text(sqlpage.uploaded_file_path('geojson_input'))::jsonb AS geojson
),
INSERT_data AS (
    INSERT INTO polygonss (polygon_title, polygon_geom)
    SELECT
        COALESCE(geojson->'properties'->>'name', 'Polygon with no name'),
        ST_Force3D(ST_SetSRID(ST_GeomFromGeoJSON(geojson->>'geometry'), 4326))
    FROM file_content
    RETURNING polygon_id
);

```
**Step 5 :** 
create polygon_map.sql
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
    ST_AsGeoJSON(polygon_geom)          AS geojson
    FROM polygons
    WHERE polygon_id=$polygon_id::INTEGER;
```



Here below a variant of **Step 4** to process geojson file where 'type' = 'FeatureCollection'. It involves a CTE to process of features and create a row per feature in the database. This example is based on the french [land registry](https://cadastre.data.gouv.fr/datasets). You have to adapt the properties depending of structure of the source file and the columns of your table. For this example, the columns are : plot_id (serial4), plot_title, plot_geom (geometry), plot_description, plot_postal_code, plot_code_land_registry, plot_last_updated, created_at, updated_at.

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
    INSERT INTO project_plots (plot_code_land_registry, plot_postal_code, plot_title, plot_description, plot_geom, plot_last_updated)
    SELECT
        COALESCE((properties->>'id'),'00000')::TEXT as plot_code_land_registry,
        COALESCE((properties->>'commune'),'00000') as plot_postal_code,
        COALESCE(
            (properties->>'commune') || ' - ' || (properties->>'id'),
            properties->>'id',
            'Parcelle sans informations'
        ) AS plot_title,
        CONCAT_WS(
            ' / ',
            'Section: ' || COALESCE(properties->>'section', 'NC'),
            'Contenance: ' || COALESCE(properties->>'contenance', '0') || ' m²',
            'Commune: ' || COALESCE(properties->>'commune', 'NC'),
            'Dernière mise à jour: ' || COALESCE(properties->>'updated', 'NC')
        ) AS plot_description,
        ST_SetSRID(
            ST_GeomFromGeoJSON(geometry),
            4326
        ) AS plot_geom,
        COALESCE((properties->>'updated'),'1970-01-01')::DATE as plot_last_updated
    FROM extracted_features
    WHERE NOT EXISTS (
        SELECT 1
        FROM project_plots
        WHERE plot_code_land_registry = extracted_features.plot_id_from_file 
    )
    RETURNING plot_id
);

```