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
  </tbody>
</table>