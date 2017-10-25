Every **Ng2ST** instance needs a column definition. This will be an array with **Column** instances.

A **Column** instance has the basic information to display a column in the table. Adittionaly can have more info like sort, filter, or disply of a custom value.

<table>
  <caption>Column interface</caption>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Required</th>
      <th>Type</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>true</td>
      <td>number</td>
      <td></td>
      <td>A unique identifier of the column in the table.</td>
    </tr>
    <tr>
      <td>title</td>
      <td>true</td>
      <td>string</td>
      <td></td>
      <td>The title to use in the table when displying the column.</td>
    </tr>
    <tr>
      <td>target</td>
      <td>true</td>
      <td>string</td>
      <td></td>
      <td>The property that this colum will display. Can use dot notation ("object.property") for nested objects</td>
    </tr>
    <tr>
      <td>filter</td>
      <td>false</td>
      <td>boolean</td>
      <td>false</td>
      <td>If the column can be filtered. A default filter will be used and not all Ng2ST implementations will take care of this parameter.</td>
    </tr>
    <tr>
      <td>sort</td>
      <td>false</td>
      <td>boolean</td>
      <td>false</td>
      <td>If data can be sorted using this column. A default sort will be used and not all Ng2ST implementations will take care of this parameter.</td>
    </tr>
    <tr>
      <td>isOptions</td>
      <td>false</td>
      <td>boolean</td>
      <td>false</td>
      <td>If this column should be treated like an options/actions column. Sort and filter will not be added on this column.</td>
    </tr>
    <tr>
      <td>customValue</td>
      <td>false</td>
      <td>CustomValueType | CustomValueType[]</td>
      <td>null</td>
      <td>If set, this column has to be displayed with a custom value.</td>
    </tr>
    <tr>
      <td>SubColumns</td>
      <td>false</td>
      <td>Column[]</td>
      <td>null</td>
      <td>If set, this column has subcolumns and a filter will not be set. Filter can be set for subcolumns.</td>
    </tr>
    <tr>
      <td>rowSpan</td>
      <td>false</td>
      <td>number</td>
      <td>1</td>
      <td>How many rows this column header needs.</td>
    </tr>
    <tr>
      <td>colSpan</td>
      <td>false</td>
      <td>number</td>
      <td>1</td>
      <td>How many cols this column header needs.</td>
    </tr>
  </tbody>
</table>