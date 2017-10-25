Some strings will be placed in the table, like a filter placeholder. This strings can be changed on runtime by configuration.

Inject the **Ng2STStringConfiguration** object in your root module or a module that will take care of this:

    ...
    import { Ng2STStringConfiguration } from 'ng2-simple-table/configuration';
    ...

    @Component({...})
    export class AppComponent {

      constructor(stringConfig: Ng2STStingConfiguration) {
        // Start to do changes.
        stringConfig.beginTransaction();

        // Call Ng2STStringConfiguration methods that start with 'set'

        // Commit changes to take place.
        stringConfig.commit();

        // Discard changes
        // stringConfig.rollBack();
      }
    }

## Methods

Every set method takes one string argument and targets only one string in the table.

<table>
 <thead>
  <tr>
   <th>Method</th>
   <th>Default</th>
   <th>Description</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>setNoData</td>
   <td>'There is no data to display.'</td>
   <td>Text that will be displayed when there is no data to show.</td>
  </tr>
  <tr>
   <td>setFilterPlaceholder</td>
   <td>'Filter'</td>
   <td>Placeholder for each filter control.</td>
  </tr>
  <tr>
   <td>setLoading</td>
   <td>'Loading...'</td>
   <td>Text to show when data is loading.</td>
  </tr>
 </tbody>
</table>

## Column title

Since every table has it's own columns, to change titles you have to use the method **changeTitle(id)** on the corresponding Ng2ST instance.