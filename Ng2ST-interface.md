The most important thing of this library is the interface Ng2ST\<T\>, where T is the type used for sorting.

Classes that implement this interface can:
- Sort data.
- Filter data.
- Do pagination.
- Hold columns definition.
- Retrieve the value of a column for a given object.
- And more.

Some implementations are avaliable under 'ng2-simple-table/implementation' or you can use the factory provided to create an instance of the desired class.

## Where it will be used

This interface is the main dependency of the 'ng2-simple-table' component, When you use this component. a Ng2ST instance has to be provided on the 'settings' parameter:

    <ng2-simple-table [settings]="ng2Instance"></ng2-simple-table>

## Implement your own instance

If no instance supply your needs, you can implement Ng2ST interface and provide that to the component.

Ng2ST interface has a generic parameter T. This parameter is the type of sort strategy to be used.

    export myNg2STInstance implements Ng2ST<SortStrategyType> {
    }