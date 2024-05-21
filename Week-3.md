# 1. Analyseren
* loading state (button)
* performance audit

# 2. Ontwerpen
## Wireflow
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 24 18" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/4020bcb2-5d28-451b-8385-cd17b3af0518">

## Loading state
### Loading
<img width="513" alt="Scherm­afbeelding 2024-05-07 om 21 40 50" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/652ed2fe-4d3a-41bd-8b77-4e488d2e2998">

### Done
<img width="597" alt="Scherm­afbeelding 2024-05-07 om 21 42 24" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/7851ca32-470f-483b-a5bb-8c4b4fd7e3af">


# 3. Bouwen
## Client site JS
### Custom Validity
```JS
var checkboxes = document.querySelectorAll('input[type="checkbox"]')
var checkboxOne = document.querySelector('input[type="checkbox"]:nth-of-type(1)')
var submit = document.querySelector('button')
var selecteerDrie = document.querySelector('.selecteer_3')



checkboxes.forEach(checkbox => {
    this.addEventListener('click', function(){
        let geselecteerdeGoals = document.querySelectorAll('input[type="checkbox"]:checked');
        console.log(geselecteerdeGoals.length)

        if(geselecteerdeGoals.length >= 3) {
            selecteerDrie.classList.remove("fat_wiggle")
            console.log('jup')
        }

        submit.addEventListener('click', function(){
            let geselecteerdeGoals = document.querySelectorAll('input[type="checkbox"]:checked');
            console.log(geselecteerdeGoals.length)
            if(geselecteerdeGoals.length < 3) {
                checkboxOne.setCustomValidity("Selecteer minimaal 3 items")
                checkboxOne.reportValidity()
                console.log('lager dan 3')
                selecteerDrie.classList.add("fat_wiggle")
            }else{
                checkboxOne.setCustomValidity("");
                console.log('hoger dan 3')
            }
        })
    })
})

submit.addEventListener('click', function(){
    let geselecteerdeGoals = document.querySelectorAll('input[type="checkbox"]:checked');
    console.log(geselecteerdeGoals.length)
    if(geselecteerdeGoals.length < 3) {
        checkboxOne.setCustomValidity("Selecteer minimaal 3 items")
        checkboxOne.reportValidity()
        console.log('lager dan 3')
        selecteerDrie.classList.add("fat_wiggle")
    }else{
        checkboxOne.setCustomValidity("");
        console.log('hoger dan 3')
    }
})
```

### Afbeelding file
```JS
let upload = document.querySelector('input[type="file"]')
let profile = document.querySelector('.profile-picture')

upload.addEventListener('change', function(event) {
    const fileUrl = event.target.files[0]
    const objectUrl = window.URL.createObjectURL(fileUrl)
    // console.log(objectUrl)
    profile.style.setProperty('--upload', `url('${objectUrl}')`)
    // profile.style.setProperty('--upload', "blue")
})
```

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

# Bouwen- Sprint 11
### Na feedback Sanne + krijn
<img width="1680" alt="Scherm­afbeelding 2024-05-21 om 12 34 54" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/ebad0759-c5b7-4fa0-b178-dd2d7af05def">
<img width="1680" alt="Scherm­afbeelding 2024-05-21 om 12 35 04" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/13b2080e-1723-4753-bade-7e4c01330492">
<img width="1680" alt="Scherm­afbeelding 2024-05-21 om 12 35 14" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/f16ebfa3-88d1-4f7f-b921-39bda77660a3">

### Feedback Justus
Flow die ik nu heb ongeveer
![WhatsApp Image 2024-05-15 at 12 21 40](https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e1ff2dd8-5ad4-4aa4-a111-945a03ec962f)

Flow die er zou moeten komen
![WhatsApp Image 2024-05-15 at 12 21 40 (1)](https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/d369fc77-8764-49cb-8555-b866917449bc)

# 5. Testen
## PageSpeed insight
https://pagespeed.web.dev/analysis/https-user-experience-enhanced-website-ew8p-onrender-com-klant-toevoegen-sdgs-1/tufzoqy3cu?form_factor=mobile
### Desktop
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 06" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e1035de2-03a1-4958-8e1c-87beb1efcbbe">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 25" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/bab56e5a-6439-47fe-a6ce-7a7f90bf0a5c">

### Mobiel
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 45 58" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/da8c0644-fa79-42f4-8de4-f5f8e9560a12">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 55" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/c34bd4fb-5d43-4fc0-946e-a63f7f9d2459">

## Browser test
### Chrome
<img width="1792" alt="Scherm­afbeelding 2024-05-07 om 21 07 36" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/ad0bd21b-ab39-4d16-8c81-6814c53739bf">
<img width="1792" alt="Scherm­afbeelding 2024-05-07 om 21 07 54" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/bb84f58b-351c-43ce-8334-7c173bf31355">
<img width="1792" alt="Scherm­afbeelding 2024-05-07 om 21 08 17" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/b136326d-3e25-4ede-a2dd-fa615552d45f">

### Fire Fox
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 08 40" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/5caefb8b-81b9-434d-8b03-2d8624d7daee">
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 09 00" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/2ac48c2c-d18d-41bc-9ea4-6fe39d774079">
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 09 08" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/c35ae1a5-d929-41de-bd02-a9198adf8333">

> De kleur van de progressbar heeft een andere kleur dan die van de huisstijl en de sliders hebben een ander uiterlijk, maar het doet nogsteeds wat het moet doen inhoudelijk

### Safari
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 09 53" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e971f8cc-eb07-4c0a-88d0-c4e35d97fd41">
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 10 10" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/242abd00-0b23-4df4-a143-824e3aafd3a4">
<img width="1680" alt="Scherm­afbeelding 2024-05-07 om 21 10 21" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/b95733c4-be8d-4c26-a631-e1960df981b6">

> Alleen de sliders zien er anders uit, maar inhoudelijk klopt het.

