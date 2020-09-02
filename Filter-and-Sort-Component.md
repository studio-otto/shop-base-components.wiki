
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
*products* - Array - required to filter or sort<br><br>
*availableSorts* - Array - has working default. looks like [{label: 'Popular', value: 'manual'}]. <br><br>
*showingSort* - Boolean - tells component to show or hide sort menu toggle - use this for current collection data scheme when products are fully loaded (to prevent resorting before collection has loaded)<br><br>
*defaultSort* - String - string field set as default, is '' (empty string) by default which sorts by manual but if "Popular" aka manual is selected it shows it as an active sorting tag.<br><br>
*availableFilters* - Array - currently supports ['type', 'size', 'price', 'color']. *Type* is pulled from product type (though if we want we could make it match filters but it makes a list of types that exist in collection. *size* pulls dynamic list from all variant sizes that exist in collection. *color* pulls from pdp-extras colors (not on by default). *price* is a fixed list of price ranges but would be easy to adjust or change. default =  ['type', 'size', 'price']<br><br>
*showingFilter* - Boolean - tells component to show or hide filter menu toggle - default = false<br><br>

#### Note
I went with slot params because it seemed appropriate to wrap it around say the product cards components. This is a little embery though so we could definitely easily adapt this to update a prop on the parent component with an action if that feels more inline with other design patterns (almost made it capable of both just in case but seemed excessive). Def let Brett know if this needs to change. 

So currently you get the filtered and sorted products as params inside the component like so
```
<filter-and-sort
      :products="currentCollection.products"
      :showing-sort="productsLoaded"
    >
      <template v-slot="filterData">
        <div v-for="product in filterData.filteredProducts">
          <CollectionProductCard :product="product" />
        </div>
      </template>
</filter-and-sort>
```