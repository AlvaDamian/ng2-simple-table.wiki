By default pagination will not be implemented except on REST implementation. A method of Ng2ST implementations has to be called.

    ...
    const initialPage = 1;
    const perPage = 15;
    ng2StInstance.addPagination(initialPage, perPage);
    ...

This will slice data and add buttons below the table that represents the available pages.