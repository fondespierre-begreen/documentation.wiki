[retour](https://github.com/fondespierre-begreen/documentation/wiki)

???

If desktop like "normal" rest api
- getPlants [ { id: int, name: string, latin: string }, ... ]
- getPlants/{id} { id: int, name: string, latin: string, description: string, picture: string }

If mobile
- getPlants [ { id: int, name: string, latin: string, description: string, picture: string }, ... ]
- getPlants/{id} done on the front in JS

???

Les POST ont besoin de review et le MCD aussi (IdQuestion et Description dans Serie ?, pas de Description dans Question ?)

???

<table>
  <thead>
    <tr>
      <th colspan="4">Endpoints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Path</th>
      <th>Method</th>
      <th>Body</th>
      <th>Response</th>
    </tr>
    <tr>
      <td>/plants</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, name: string, latin: string, description: string, picture: string }, ... ]</td>
    </tr>
    <tr>
      <td>/plants/{id}</td>
      <td>GET</td>
      <td></td>
      <td>{ id: int, name: string, latin: string, description: string, picture: string }</td>
    </tr>
    <tr>
      <td>/tests</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, question: string, field: string, choices: array }, ... ]</td>
    </tr>
    <tr>
      <td>/tests/{id}</td>
      <td>GET</td>
      <td></td>
      <td>{ id: int, question: string, field: string, choices: array }</td>
    </tr>
    <tr>
      <td>/learners</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, firstname: string, lastname: string }, ... ]</td>
    </tr>
    <tr>
      <td>/learners/{id}</td>
      <td>GET</td>
      <td></td>
      <td>{ id: int, firstname: string, lastname: string }</td>
    </tr>
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>/test</td>
      <td>POST</td>
      <td>{ description: string }</td>
      <td>{ id: int }</td>
    </tr>
    <tr>
      <td>/test/confirm</td>
      <td>POST</td>
      <td>[ { idSerie: int, idPlant: int, question: string, PlantField: string, choices: [ { idPlant: int,  } ] }, ... ]</td>
      <td></td>
    </tr>
  </tbody>
</table>