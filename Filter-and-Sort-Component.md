
### filter & sort
To use this use this:
```
<filter-and-sort
      :products="currentCollection.products"
      :showing-sort="productsLoaded"
    >
      <template v-slot="filterData">
        <div>ok:{{ filterData.filteredProducts.length }}</div>
      </template>
</filter-and-sort>
```

#### Available Props for FilterAndSort component:
*products* - Array - required to filter or sort
*availableSorts* - Array - has working default. looks like [{label: 'Popular', value: 'manual'}]. 
*showingSort* - Boolean - tells component to show or hide sort menu toggle - use this for current collection data scheme when products are fully loaded (to prevent resorting before collection has loaded)
*defaultSort* - String - string field set as default, is '' (empty string) by default which sorts by manual but if "Popular" aka manual is selected it shows it as an active sorting tag.
*availableFilters* - Array - currently supports ['type', 'size', 'price', 'color']. *Type* is pulled from product type (though if we want we could make it match filters but it makes a list of types that exist in collection. *size* pulls dynamic list from all variant sizes that exist in collection. *color* pulls from pdp-extras colors (not on by default). *price* is a fixed list of price ranges but would be easy to adjust or change. default =  ['type', 'size', 'price']
*showingFilter* - Boolean - tells component to show or hide filter menu toggle - default = false
