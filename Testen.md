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

<br>

Als ik een avif srcset toevoeg dan krijg ik een foutmelding en worden niet alle images geladen:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/425cf7e6-26bb-4f77-949c-b45a656841f6)

``` html
   <source srcset="https://fdnd-agency.directus.app/assets/<%= vraag.image.id %>?format=avif" type="image/avif">
   <source srcset="https://fdnd-agency.directus.app/assets/<%= vraag.image.id %>?format=webp" type="image/webp">
```

En als ik alleen de webp erbij heb dan word wel alles ingeladen en krijg ik niet dezelfde fout:

![image](https://github.com/koeenm/-Sprint-10-user-experience-enhanced-website/assets/144009715/68589ee0-ae2d-401d-a961-547d85084266)

``` html
   <source srcset="https://fdnd-agency.directus.app/assets/<%= vraag.image.id %>?format=webp" type="image/webp">
```


