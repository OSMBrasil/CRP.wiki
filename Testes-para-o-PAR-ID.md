```php
<?php
$url = 'https://github.com/datasets-br/city-codes/raw/master/data/br-city-codes.csv';

// CARGA:
$NOM = []; // Nome Oficial de Município
if (($handle = fopen($url, "r")) !== FALSE) { // só SP
    while (($x = fgetcsv($handle, 1000, ",")) !== FALSE) if (count($x)>2 && $x[1]=='SP') $NOM[]=$x[0];
    fclose($handle);
} else
   exit("\nERRO ao abrir planilha das cidades em \n\t$url\n");
$NF[]=[]; // Abrev-Nome

// // PROCESSO 1
$N = array_map(
        function ($x) { $x=strtoupper(desacent($x)); return ['',1,$x,$x]; }
                        // usado, sem preposicao, original
       ,$NOM
);
for($i=0; $i<count($N); $i++) {
  $aux = 0;
  $N[$i][2] = preg_replace('/ (?:D[AO]S?|DE) /', ' ', $N[$i][2], -1, $aux);
  $pals = explode(' ',$N[$i][2]);
  $N[$i][1] = count($pals);
  if ($N[$i][1]==1 && strlen($N[$i][2])==3)  setNF( $N[$i], $N[$i][2] );
  elseif ($N[$i][1]==3)  setNF( $N[$i], iniciais($pals) );
}

$i=1;
$out = '';
$TOT = $T2 = count($N);
foreach ($N as $r) {
  $x= "\n $i. $r[0] = $r[3]";
  if ($r[0]) print $x;
  else { $out .= $x; $T2--; }
  $i++;
}
$T1 = $TOT - $T2;
print "\n ... de TOT=$TOT temos $T1 sem resolver e $T2 resolvidas. \n$out\n";

// // // LIB

function desacent($str) {
        return iconv('UTF-8', 'ASCII//TRANSLIT', $str);
}

function setNF(&$r,$abrev) {
  global $NF;
  if (isset($NF[$abrev])) { print "\n -- COLISAO EM $abrev ($r[3])"; return false; }
  $NF[$abrev] = $r[3];
  $r = [ $abrev, $r[1], $r[2], $r[3] ];
  return true;
}

function iniciais($pals) {
  $ini = '';
  foreach($pals as $p) $ini.=substr($p,0,1);
  return $ini;
}
?>
```

## Resultados preliminares

De um total de 645 nomes, 47 tiveram suas siglas obtidas por estas regras básicas, 

* Regra do nome de 3 letras: apenas 4 nomes, `ITU`, `JAU`, `POA` e `URU`.

* Regras das iniciais das 3 palavras sem preposição: 43 nomes. Amostra: `ASB`= AGUAS DE SANTA BARBARA, `ASB`= AGUAS DE SANTA BARBARA, `ASP`= AGUAS DE SAO PEDRO, `BES`= BOA ESPERANCA DO SUL, ...,  `VGP`= VARGEM GRANDE PAULISTA, `VGS`= VARGEM GRANDE DO SUL, `VAA`= VISTA ALEGRE DO ALTO.

### Tratamento das colisões

* `SJB` ficou com SAO JOSE DO BARREIRO  (de 1859 com ~4100 mil habitantes), SAO JOAQUIM DA BARRA de 1898 é só alguns anos mais nova, mas tem ~51000 mil habitantes, 12 vezes mais. A regra de qualquer forma é a data de fundação (cuidado com casos de mudança maior de nome, aí o correto seria usar a data de renomeação se for mais do que simples acentos).

* `SAA` ficou com SANTO ANTONIO DA ALEGRIA. fundada em  1866 (SANTO ANTONIO DO ARACANGUA é de 1923 e de qualquer forma a ordem alfabética ditaria mesmo resultado)

* `SAP` ficou com SANTO ANTONIO DE POSSE, fundada em 1850 (22200 mil hab), ao invés de SANTO ANTONIO DO PINHAL	 (1860 e 6500 mil hab).

