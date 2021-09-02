[retour](https://github.com/fondespierre-begreen/documentation/wiki)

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
      <th>Request Body</th>
      <th>Response Body</th>
    </tr>
    <tr>
      <td>/plants</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, name: string, latin: string }, ... ]</td>
    </tr>
    <tr>
      <td>/plants/{id}</td>
      <td>GET</td>
      <td></td>
      <td>{ id: int, name: string, latin: string, description: string, picture: string }</td>
    </tr>
    <tr>
      <td>/series</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, createdAt: string, total: int }, ... ]</td>
    </tr>
    <tr>
      <td>/series/{id}</td>
      <td>GET</td>
      <td></td>
      <td>[ { id: int, idSerie: int, description: string, plantField: string, choices: array }, ... ]</td>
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
      <td>{ id: int, firstname: string, lastname: string, tests: [ { id: int, createdAt: string }, ... ], plants: [ { id: int, name: string, latin: string }, ... ] }</td>
    </tr>
    <tr>
      <td>/test</td>
      <td>GET</td>
      <td></td>
      <td>{ lastIdSerie: int, lastIdQuestion: int, lastIdChoice: int }</td>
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
      <td>{ serie: { id: int, createdAt: string }, questions: [ { id: int, description: string, plantField: string, idSerie: int, idPlant: int, idChoice: int, choices: [ { id: int, description: string, idQuestion: int, idPlant: int }, ... ] }, ... ] }</td>
      <td></td>
    <tr>
      <td>/plants</td>
      <td>POST</td>
      <td>{ name: string, latin: string, description: string, picture: string }</td>
      <td></td>
    </tr>
  </tbody>
</table>