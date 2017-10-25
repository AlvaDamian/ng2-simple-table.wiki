This library will let you set the style of all tables that use and other things. You should do this or your table will have no CSS applied.

Inject the **Ng2STCSSConfiguration** object in your root component:

    ...
    import { Ng2STCSSConfiguration } from 'ng2-simple-table/configuration';
    ...

    @Component({...})
    export class AppComponent {
    
      constructor(cssConfig: Ng2STCSSConfiguration) {
        // do some css configurations.
      }
    }

CSS configuration can be changed during runtime and all tables will be updated will the new values.

## Methods

Every method available in **Ng2STCSSConfiguration** will recieve one parameter (string | string[] | Set\<string\>) and target only one part of the view.

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>CSS selector</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>setTable</td>
      <td>table</td>
    </tr>
    <tr>
      <td>setCaretAsc</td>
      <td>table thead tr th span a i</td>
    </tr>
    <tr>
      <td>setCaretDesc</td>
      <td>table thead tr th span a i</td>
    </tr>
    <tr>
      <td>setPagination</td>
      <td>table tfoot tr td nav ul</td>
    </tr>
    <tr>
      <td>setPaginationItem</td>
      <td>table tfoot tr td nav ul li</td>
    </tr>
    <tr>
      <td>setPaginationLink</td>
      <td>table tfoot tr td nav ul li a</td>
    </tr>
    <tr>
      <td>setPaginationActiveItem</td>
      <td>table tfoot tr td nav ul li</td>
    </tr>
    <tr>
      <td>setFilterControl</td>
      <td>table thead tr th input</td>
    </tr>
  </tbody>
</table>