Transformando dados do `osm_planet_br` em relatórios de CEP.

```sql
CREATE INDEX idx_planet_osm_point_tags_cep ON planet_osm_point ( (tags ->>'addr:postcode') );
-- acrescer idx_ref para citar OSM, IBGE, etc. junto ao gtype.
CREATE TABLE kx_br_ceps_from_osm AS
 select 'n' gtype, c.uf, replace(c.lexlabel,'.','_')  as municip, 
       pt.tags->>'addr:postcode' as cep,
       count(*) n
 from public.vw_osm_city_polygon c INNER JOIN planet_osm_point pt 
     ON st_contains(c.way,pt.way)
 where pt.tags?'addr:postcode'
 GROUP BY 1,2,3,4
;
INSERT INTO kx_br_ceps_from_osm(gtype,uf,municip,cep,n)
 select 'w' gtype, c.uf, replace(c.lexlabel,'.','_')  as municip, 
       pt.tags->>'addr:postcode' as cep,
       count(*) n
 from public.vw_osm_city_polygon c INNER JOIN planet_osm_line pt 
     ON st_contains(c.way,pt.way)
 where pt.tags?'addr:postcode'
 GROUP BY 1,2,3,4
;
INSERT INTO kx_br_ceps_from_osm(gtype,uf,municip,cep,n)
 select 'r' gtype, c.uf, replace(c .lexlabel,'.','_')  as municip, 
       pt.tags->>'addr:postcode' as cep,
       count(*) n
 from public.vw_osm_city_polygon c INNER JOIN planet_osm_polygon pt 
     ON c.way && pt.way AND st_contains(c.way,pt.way)
 where pt.tags?'addr:postcode'
 GROUP BY 1,2,3,4
;

--- for all, IMPORTANT:
UPDATE kx_br_ceps_from_osm set cep= replace(replace(cep,'-',''),'.',''); -- normalize
DELETE FROM kx_br_ceps_from_osm WHERE cep!~ '^\d{8,8}$'; -- ~100

-- report:
SELECT count(distinct cep),count(*) from kx_br_ceps_from_osm;  -- 20355 | 24151
SELECT count(distinct cep) from kx_br_ceps_from_osm where n>1;  -- 6648
SELECT count(distinct uf||municip) from kx_br_ceps_from_osm where n>1;  -- 1116
CREATE VIEW vw_kx_br_ceps_from_osm AS
      SELECT uf, municip, cep,
         round(SUM(sqrt(n)+ CASE WHEN n<4 THEN n-1 ELSE 2 END)) idx_confirm,
         max(idx_ref)||'-'||array_to_string(array_agg(distinct gtype),'') idx_ref 
      FROM kx_br_ceps_from_osm 
      -- WHERE uf=%L AND municip=%L 
      GROUP BY 1,2,3
      ORDER BY cep
;
```
## Criando arquivos
Linhas de shell para preparar o diretório `/tmp/stable`  com o material:
```sh
rm -r /tmp/stable
# gera mkdir das pastas:
psql -c "select distinct 'mkdir /tmp/stable/'||uf from kx_br_ceps_from_osm"
#... rodar script gerado por copy/paste no terminal
```
Comando SQL para a formação dos arquivos `.csv` de CEPs de cada município, via SQL `COPY`:

```sql
-- select distinct 'mkdir /tmp/stable/'||uf from kx_br_ceps_from_osm;
-- chown  -R postgres:postgres /tmp/stable/
SELECT copy_csv(
  uf||'/'||municip||'.csv'
  ,format('
      SELECT cep, idx_confirm, idx_ref 
      FROM vw_kx_br_ceps_from_osm 
      WHERE uf=%L AND municip=%L
     ', uf, municip
   )
  ,true --header
  ,'/tmp/stable/'  -- base path
) FROM (
  select distinct uf,municip from kx_br_ceps_from_osm order by 1
) t;  -- 1787 arquivos. Quando houverem mais refs reuinir com ';'.
```

PS: para a situação do CEP no OSM em 2018 ver https://forum.openstreetmap.org/viewtopic.php?id=61604

A função de cópia faz parte da lib do projeto, 
```sql
/**
 * COPY TO CSV HEADER.
 */
CREATE or replace FUNCTION copy_csv(
  p_filename  text,
  p_query     text,
  p_useheader boolean = true,
  p_root      text    = '/tmp/'
) RETURNS text AS $f$
BEGIN
  EXECUTE format(
    'COPY (%s) TO %L CSV %s'
    ,p_query
    ,p_root||p_filename
    ,CASE WHEN p_useheader THEN 'HEADER' ELSE '' END
  );
  RETURN p_filename;
END;
$f$ LANGUAGE plpgsql STRICT;
```