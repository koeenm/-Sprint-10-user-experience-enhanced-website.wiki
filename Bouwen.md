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

## Image optimization

Om pagina's sneller te kunnen laden kan je je images een avif of webp bestand maken. Krijn heeft woensdag laten zien hoe je dat met een paar regels code voor elkaar kan krijgen.

``` html
        <picture>
            <source srcset="https://fdnd-agency.directus.app/assets/<%= aanbod.image.id %>?format=avif" type="image/avif">
            <source srcset="https://fdnd-agency.directus.app/assets/<%= aanbod.image.id %>?format=webp" type="image/webp">
            <img src="https://fdnd-agency.directus.app/assets/<%= aanbod.image.id %>" width="<%= aanbod.image.width %>" height="<%= aanbod.image.height %>" alt="<%- aanbod.title %>">
        </picture>
```

Voor deze html:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/72443b8f-6369-466a-bc58-e1eb53306bf6)

Na deze html:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/ef11bb5a-aaea-48c5-a58e-20fa817c6152)

## Meta view transition

Ik heb in mijn head deze regel code toegevoegd:

``` html
<meta name="view-transition" content="same-origin" />
```

Deze regel zorgt er voor dat wanneer je van pagina naar een andere pagina navigeert op mijn website hij niet in een keer overspringt naar de nieuwe pagina, maar hij naar die pagina toe fade

## Like button stylen

Ik heb nu nog een standaard checkbox als like knop:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/2d0b3f28-ee70-4a80-8c67-edff1f3bfdcf)

Dit wil ik veranderen naar een hartje en om de checkbox te veranderen moet ik daar het volgende voor doen:







