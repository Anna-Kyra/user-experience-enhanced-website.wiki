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
