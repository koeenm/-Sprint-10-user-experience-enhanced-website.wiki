## Image sizing

Ik heb in mijn html mijn images een webp meegegeven, waardoor mijn performance aanzienlijk vooruit ging:

Deze score was voordat ik mijn images een webp heb meegegeven:

``` html 
<source srcset="https://fdnd-agency.directus.app/assets/<%= aanbod.image.id %>?format=webp" type="image/webp">
```

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/7e6e56a3-2217-4c50-951e-4292451eab93)

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/72443b8f-6369-466a-bc58-e1eb53306bf6)

Nadat ik die regel heb toegevoegd:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/2fc6e639-831e-47cd-b80d-07ee9b837428)

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/ef11bb5a-aaea-48c5-a58e-20fa817c6152)

De serve images in next gen format pop up is weg, en de properly size images is met 5,000 KiB gedaald

