# PROJECT EVIDENCE CONTEXT
PROJECT=target
FILES=31
GENERATED=2026-08-31T01:24:19.186737

## EVIDENCE_POLICY

This context contains repository evidence.
Signals are not guaranteed business features.
Do not infer unsupported functionality.
Prefer explicit files, dependencies and source evidence.
If evidence is insufficient, omit the claim.

## STACK
LANG=HTML,JSON,Markdown,YAML
TECH=Leaflet[high]

## STRUCTURE
ROOTS=data(5),visor13.html(1),visor3.html(1),base1.html(1),visor7.html(1),index6.html(1),visor4.html(1),index1.html(1),index.html(1),visor1.html(1),index7.html(1),index4.html(1),visor10.html(1),.gitattributes(1),index3.html(1),visor6.html(1),index5.html(1),README.md(1),visor12.html(1),visor2.html(1),visor5.html(1),proyecto1.html(1),visor8.html(1),visor9.html(1),index2.html(1),visor11.html(1),.github(1)

## KEY_FILES
README.md,.github/workflows/readme.yml

## CAPABILITY_SIGNALS
Autenticación [confidence=medium]
  auth [index6.html:874]
  auth [index.html:969]
  auth [index7.html:969]
  auth [index5.html:742]
Mapas / cartografía [confidence=medium]
  leaflet [visor13.html:8]
  mapa [visor13.html:323]
  leaflet [visor3.html:8]
  mapa [visor3.html:180]
  leaflet [base1.html:8]
  mapa [base1.html:87]
  leaflet [visor7.html:8]
  mapa [visor7.html:198]
Exportación [confidence=low]
  export [index3.html:1134]
  exportar [index3.html:1134]
  csv [index3.html:1938]
Carga de archivos [confidence=medium]
  document [visor13.html:1257]
  document [visor3.html:847]
  archivo [base1.html:87]
  document [base1.html:194]
  document [visor7.html:842]
  upload [index6.html:290]
  document [index6.html:1727]
  document [visor4.html:1863]
Reportes / analítica [confidence=low]
  report [index3.html:667]
  reporte [index3.html:667]
Procesamiento de datos [confidence=medium]
  etl [visor13.html:1777]
  etl [visor3.html:1187]
  etl [visor7.html:1207]
  etl [visor4.html:2187]
  etl [visor1.html:1365]
  etl [visor10.html:1232]
  etl [index3.html:1830]
  etl [visor6.html:1143]

## EXISTING_README
# ALGARROBO_WEB

## DEPLOYMENT_FILES
.github/workflows/readme.yml

## README_RULES

Generate README.md only from repository evidence.
Do not invent features.
Do not invent technologies.
Do not invent endpoints.
Do not invent database tables.
Do not invent environment variables.
Do not invent commands.
Do not infer production architecture from filenames alone.
Treat capability signals as signals, not confirmed features.
Prefer explicit source evidence.
Omit unsupported sections.