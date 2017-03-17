Documentació de la API

{| class="wikitable"
!colspan="3"|Request
|-
!colspan="3"|GET /api/nvots/{tema_id}
|-
!Param
!Values
!Description
|-
| tema_id
| integer
| ID del tema del que volem saber el nº de vots que té
|}

Aquesta response retorna les dades en format '''JSON''', però podria tenir altres formats (XML, plain text):
{| class="wikitable"
!colspan="3"|Response : JSON
|-
!colspan="3"|GET /api/nvots/{tema_id}
|-
!Param
!Values
!Description
|-
| status
| "OK" / "ERROR"
| Estat intern de la consulta/acció
|-
| nvots
| integer
| Total de vots per al tema
|-
| tema_id
| integer
| ID del tema consultat
|}

Per exemple, per testejar-la:
 $ curl http://localhost:8000/api/nvots/1
 {"status":"OK","tema_id":"1","nvots":1}

