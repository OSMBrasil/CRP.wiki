```sql
CREATE INDEX idx_planet_osm_point_tags_cep ON planet_osm_point ( (tags ->>'addr:postcode') );

CREATE TABLE kx_br_ceps_from_osm AS
 select 'n' gtype, c.uf, replace(c.lexlabel,'.','_')  as municip, 
       pt.tags->>'addr:postcode' as cep,
       count(*) n
 from public.vw_osm_city_polygon c INNER JOIN planet_osm_point pt 
     ON st_contains(c.way,pt.way)
 where pt.tags?'addr:postcode'
 GROUP BY 1,2,3
;
--ALTER TABLE kx_br_ceps_from_osm ADD COLUMN gtype "char" DEFAULT 'n';

INSERT INTO kx_br_ceps_from_osm
 select 'w' gtype, c.uf, replace(c.lexlabel,'.','_')  as municip, 
       pt.tags->>'addr:postcode' as cep,
       count(*) n
 from public.vw_osm_city_polygon c INNER JOIN planet_osm_line pt 
     ON st_contains(c.way,pt.way)
 where pt.tags?'addr:postcode'
 GROUP BY 1,2,3
;

-- INSERT INTO kx_br_ceps_from_osm SELECT 'w' gtype, * FROM kx_br_ceps_from_osmway;
```