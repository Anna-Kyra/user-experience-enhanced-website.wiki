# 1. Analyseren
* loading state (button)
* performance audit

# 2. Ontwerpen
## Wireflow
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 24 18" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/4020bcb2-5d28-451b-8385-cd17b3af0518">

# 3. Bouwen
## GET routes
```JS
app.get('/klant-toevoegen-gegevens/:id', function (request, response) {  
    Promise.all([
        fetchJson(apiUrl + '/hf_companies/' + request.params.id + '/?fields=*,logo.id,logo.height,logo.width'),
        fetchJson(apiUrl + `/hf_stakeholders/?filter={"company_id":"${request.params.id}"}`)
    ]).then(([companiesData, stakeholdersData]) => {
        response.render('vragenlijst-gegevens', {
            sdgs: sdgData.data,
            companies: companiesData.data
        })
    })
})

app.get('/klant-toevoegen-sdgs/:id', function (request, response) {  
    Promise.all([
        fetchJson(apiUrl + '/hf_companies/' + request.params.id + '/?fields=*,logo.id,logo.height,logo.width'),
        fetchJson(apiUrl + `/hf_stakeholders/?filter={"company_id":"${request.params.id}"}`)
    ]).then(([companiesData, stakeholdersData]) => {
        response.render('vragenlijst-sdgs', {
            sdgs: sdgData.data,
            companies: companiesData.data
        })
    })
})

app.get('/klant-toevoegen-scores/:id', function (request, response) {  
    Promise.all([
        fetchJson(apiUrl + '/hf_companies/' + request.params.id + '/?fields=*,logo.id,logo.height,logo.width'),
        fetchJson(apiUrl + `/hf_stakeholders/?filter={"company_id":"${request.params.id}"}`)
    ]).then(([companiesData, stakeholdersData]) => {
        response.render('vragenlijst-scores', {
            sdgs: sdgData.data,
            companies: companiesData.data
        })
    })
})
```

## Posten

### Post 1

```HTML
<input type="checkbox" name="sdg" id="sdgs<%= sdg.number%>" value="<%= sdg.number%>">
```

```JS
app.post('/klant-toevoegen-scores/:id', (request, response) => { //post route naar / met response request
    console.log(request.body); // log request body in console
    const sdgId = request.body.sdg; // haal sdg uit request body
    console.log(sdgId);
    if (sdgId) {
        response.redirect(`/klant-toevoegen-scores/${request.params.id}?sdgIds=${sdgId}`); // redirect naar scoreboard net de sdgId
    } else {
        response.redirect('/klant-toevoegen-sdgs/:id?error=true'); // brengt error
    }
})

app.get('/klant-toevoegen-scores/:id', function (request, response) {  
    const filteredSdgs = sdgData.data.filter(sdg => request.query.sdgIds.includes(sdg.number)) // filtert de sdgs die zijn aangekruist bij de checkboxes 
    console.log(sdgData.data)
    Promise.all([
        fetchJson(apiUrl + '/hf_companies/' + request.params.id + '/?fields=*,logo.id,logo.height,logo.width'),
        fetchJson(apiUrl + `/hf_stakeholders/?filter={"company_id":"${request.params.id}"}`)
    ]).then(([companiesData, stakeholdersData]) => {
        response.render('vragenlijst-scores', {
            sdgs: sdgData.data,
            sdgs: filteredSdgs,
            companies: companiesData.data
        })
    })
```

### Post 2/3
```JS
app.post('/klant-toevoegen-scores/:id', (request, response) => { //post route naar / met response request
    console.log(request.body); // log request body in console
    const sdgId = request.body.sdg;
    const selectSdgId = request.body.selectSdg; // haal sdg uit request body
    // console.log(sdgId);


    


    
    if (sdgId) {
        request.body.sdg.forEach(async function(sdg) {
            await fetch('https://fdnd-agency.directus.app/items/hf_scores', {
                method: 'POST',
                body: JSON.stringify({
                sdg_id: sdg,
                stakeholder_id: request.body.stakeholder_id, // <-- Hier wil je iets dynamisch, eigenlijk
                score: 0
                }),
                headers: {
                'Content-type': 'application/json; charset=UTF-8'
                }
            })
        })
        response.redirect(`/klant-toevoegen-scores/${request.params.id}?sdgIds=${sdgId}`); // redirect naar scoreboard net de sdgId
    }
    if (selectSdgId) {
        request.body.selectSdg.forEach(async function(selectSdg) {
            await fetch('https://fdnd-agency.directus.app/items/hf_scores', {
                method: 'POST',
                body: JSON.stringify({
                    sdg_id: request.body.sdg_id,
                    stakeholder_id: request.body.stakeholder_id, // <-- Hier wil je iets dynamisch, eigenlijk
                    score_id: selectSdg
                }),
                headers: {
                'Content-type': 'application/json; charset=UTF-8'
                }
            })
        })
        console.log(request.body.sdg_id)
        console.log(request.body.stakeholder_id)
        console.log(request.body.selectSdg)
        response.redirect(`/klant-toevoegen-scores/${request.params.id}?sdgIds=${request.body.sdg_id}`); // redirect naar scoreboard net de sdgId
    } else {
        response.redirect('/klant-toevoegen-sdgs/:id?error=true'); // brengt error
    }


})
```
Het sturen van de scores van de geselecteerde sdgs werkt nog niet. Werkte wel, maar alleen met een score en zonder sdg id en stakeholder id.


# 5. Testen
https://pagespeed.web.dev/analysis/https-user-experience-enhanced-website-ew8p-onrender-com-klant-toevoegen-sdgs-1/tufzoqy3cu?form_factor=mobile
## Desktop
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 06" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e1035de2-03a1-4958-8e1c-87beb1efcbbe">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 25" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/bab56e5a-6439-47fe-a6ce-7a7f90bf0a5c">

## Mobiel
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 45 58" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/da8c0644-fa79-42f4-8de4-f5f8e9560a12">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 55" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/c34bd4fb-5d43-4fc0-946e-a63f7f9d2459">

