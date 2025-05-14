## Screen View

<img width="943" alt="image" src="https://github.com/user-attachments/assets/5fedcb66-aa9e-48a1-864e-39a7247021e7" />


## Filter Container Structure

This creates a Bootstrap card layout containing the filter options.
~~~
<div class="row mb-4">
    <div class="col-md-4">
        <div class="card">
            <div class="card-body">
                <h5 class="card-title">Filter Options</h5>
                <form id="filterForm" class="mt-3">
~~~

## Three Main Filters

- **Lifestyle Filter**: Allows filtering by different lifestyle options
- **Category Filter**: Filters by budget categories
- **Retirement Type Filter**: Filters by retirement types

Each filter follows the same pattern:
~~~
<div class="mb-3">
    <label for="[filterName]" class="form-label">[Label]</label>
    <select class="form-select" id="[filterName]" name="[nameAttribute]">
        <option value="">All [Options]</option>
        <c:forEach items="${items}" var="item">
            <option value="${item.id}" ${item.id == selected ? 'selected' : ''}>
                ${item.description}
            </option>
        </c:forEach>
    </select>
</div>
~~~

## Filter Control Buttons

- "Apply Filters" submits the form with selected filters
- "Reset" clears all filter selections

~~~
<button type="button" class="btn btn-primary" onclick="submitFilter()">Apply Filters</button>
<button type="button" class="btn btn-secondary" onclick="resetFilters()">Reset</button>
~~~

## Hidden Pagination Fields

~~~
<input type="hidden" name="page" value="0">
<input type="hidden" name="size" value="${param.size}">
~~~

## Javascript Functions

~~~
// Submits the filter form
function submitFilter() {
    document.getElementById('filterForm').submit();
}

// Resets all filters to default values
function resetFilters() {
    document.getElementById('lifestyleFilter').value = '';
    document.getElementById('categoryFilter').value = '';
    document.getElementById('retirementTypeFilter').value = '';
    submitFilter();
}
~~~

The filter system works by:
1. User selects desired filters from dropdowns
2. Clicking "Apply Filters" submits the form to the server
3. The server processes the filter parameters and returns filtered results
4. The filtered data is displayed in the table below the filter section
5. Users can reset filters using the "Reset" button

The system integrates with pagination, allowing users to:
- Filter large datasets
- Navigate through filtered results
- Maintain filter selections while changing pages
- Adjust the number of items shown per page

All of this is built using Bootstrap 5's styling components for a clean, responsive interface.






