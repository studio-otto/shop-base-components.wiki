### Search

To use the search use it like this
```
    <Search
      :domain="https://miaouxx.myshopify.com'"
    />
```
or it'll default to same domain if domain prop is left out. 
#### If on localhost
You need to proxy your search requests. Use a cors proxy like:
```
    <Search
      :domain="'https://cors-anywhere.herokuapp.com/https://miaouxx.myshopify.com'"
    />
```
