# Bouwen

## Layout Shift

Om te voorkomen dat de gebruiker van je site zich verdwaald in je website kan je proberen dat te voorkomen door middel van layout shifts. Dit zorgt ervoor dat de hoogte en breedte van de plaatjes al word geladen in de html, voordat het plaatje zelf al is geladen. Dit zorgt ervoor dat je website niet op en neer daalt.

Als eerste moet je de hoogte en breedte van de specifieke plaatjes ophalen uit de database.

``` js
app.get('/aanbod', function (request, response) {
  fetchJson(apiUrl + '?fields=*,image.id,image.height,image.width' + '?filter={%22type%22:%aanbod%22}').then((apiData) => {
    response.render('paginas/aanbod', {
      initiatiefAanbod: apiData.data
```

En hierna kan je in de html van het plaatje deze hoogte en breedte meegeven

``` html
                    <img src="https://fdnd-agency.directus.app/assets/<%= vraag.image.id %>"  width="<%= vraag.image.width %>" height="<%= vraag.image.height %>"
```


