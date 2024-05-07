# 1. Analyseren
* juiste `<width>` en `<height>` op `<img>`
* `<picture>` en `<source>` gebruiken om het laden kleiner te maken met avif en webp via directus.
* loading skeleton

# 2. Ontwerpen
<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 03 19" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/da7d91ae-8e48-4a9f-9d26-178af7c2b0c7">
<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 03 25" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/f320e9ba-8a8d-4aad-9473-19948bcac10e">
<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 03 34" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e5c3d4e4-e03d-4228-97d5-6d187768f536">

# 3. Bouwen
## Webp/avif, afbeeldingen resizen

```HTML
<picture>
                <source srcset="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>?avif" type="image/avif">
                <source srcset="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>?webp" type="image/webp">
                <img src="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>" alt="" height="<%= companies.logo.height %>" width="<%= companies.logo.width %>">
            </picture>
```
```JS
app.get('/klant-toevoegen/:id', function (request, response) {  
    fetchJson(apiUrl + '/hf_companies/' + request.params.id + '/?fields=*,logo.id,logo.height,logo.width').then((companiesData) => {
        fetchJson(apiUrl + `/hf_stakeholders/?filter={"company_id":"${request.params.id}"}`).then((stakeholdersData) => { 
            response.render('vragenlijst-gegevens', {
                sdgs: sdgData.data,
                companies: companiesData.data
            })
        })
    })
})
```

# Test
## Sim daltonism
### Deuteranopia


<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 06" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/3f16e272-2976-405b-8ac2-7e8ea2a6e4f4">
### Deuteranomaly

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 18" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/abce8b4c-861a-4778-aa78-da86e5eddbf5">
### Protanopia

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 25" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/0b2be97f-8ddf-4210-ac84-a2abd490e2d8">
### Protanomaly

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 30" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/f4098644-caf6-4c06-bcf9-a509b1c9b6cd">
### Tritanopia

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 41" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/640abf5f-6faf-4817-8ade-18d8de3f07e1">
### Tritanomaly

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 47" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/50a53e74-d649-4b8d-ac16-94f315e1ceae">
### Monochramacy

<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 52" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/16d6b979-162b-448e-bf0e-153b88f56b09">
### Partial Monochromic
<img width="865" alt="Scherm­afbeelding 2024-04-26 om 10 09 58" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/14dc3c3d-bf15-40c3-a180-ef903cda691c">

