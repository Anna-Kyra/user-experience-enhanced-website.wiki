# Break the web
## Performance test
https://pagespeed.web.dev/analysis/https-user-experience-enhanced-website-ew8p-onrender-com-klant-toevoegen-sdgs-1/tufzoqy3cu?form_factor=mobile
### Desktop
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 06" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/e1035de2-03a1-4958-8e1c-87beb1efcbbe">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 25" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/bab56e5a-6439-47fe-a6ce-7a7f90bf0a5c">

De afbeeldingen moet ik nog op een goed formaat zetten, dit heb ik wel gedaan bij het dashboard met het company logo.
(Had dit niet gedaan met de sdg's omdat de afbeeldingen erg groot werden met alleen de HTML)

### Mobiel
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 45 58" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/da8c0644-fa79-42f4-8de4-f5f8e9560a12">
<img width="1100" alt="Scherm­afbeelding 2024-05-07 om 20 46 55" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/c34bd4fb-5d43-4fc0-946e-a63f7f9d2459">

## Javascript
Heb geprobeerd om de website te laten werken zonder Javascript. Had eerst de button die bij de sdg's kiezen eerst op disabled staan, maar dit was geen goed idee. Nu zit er een custom validity op, maar wanneer de javascript eraf is kan je meteen door met het formulier.

Verder kan de afbeelding bij de gegevens niet weergegeven worden. Maar er kan wel een afbeelding gekozen worden (moet dit alleen nog posten).

## Muis/Trackpad

https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/cec4a6a7-0684-42ca-b2fa-0f5b68faa684


Heb mij erg gefocust om de tab overal te kunnen krijgen.


## Kleurenblindheid
[Wiki link](https://github.com/Anna-Kyra/user-experience-enhanced-website/wiki/Week-2#sim-daltonism)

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

# Lay out Shift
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

# Loading optimization 
* Ik heb geen lazy loading gebruikt, omdat alles boven de vouw gebeurt (er is geen scroll aanwezig).
* Ben nog niet aan toegekomen om een loading skeleton te maken en toe te passen
* Wilde voor de sliders al posten wanneer de slider word veranderd. Om dit te laten zien was het de bedoeling om een loading state te maken per slider en een vinkje wanneer dit is afgerond. Ik was hier nog niet aan toegekomen, omdat ik met het posten met de sliders in de knoei was gekomen. 
Ik heb hiervoor wel schetsen gemaakt (zie hieronder).

### Loading
<img width="513" alt="Scherm­afbeelding 2024-05-07 om 21 40 50" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/652ed2fe-4d3a-41bd-8b77-4e488d2e2998">

### Done
<img width="597" alt="Scherm­afbeelding 2024-05-07 om 21 42 24" src="https://github.com/Anna-Kyra/user-experience-enhanced-website/assets/144000242/7851ca32-470f-483b-a5bb-8c4b4fd7e3af">

# Responsive images
## Webp/avif, afbeeldingen resizen
### Company logo
```HTML
            <picture>
                <source srcset="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>?avif" type="image/avif">
                <source srcset="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>?webp" type="image/webp">
                <img src="https://fdnd-agency.directus.app/assets/<%= companies.logo.id %>" alt="" height="<%= companies.logo.height %>" width="<%= companies.logo.width %>">
            </picture>
```

### SDG's
```HTML
		<picture>
			<source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon.id %>?format=avif" type="image/avif">
			<source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon.id %>?format=webp" type="image/webp">
			<img src="https://fdnd-agency.directus.app/assets/<%= sdg.icon.id %>" alt="<%= sdg.title %>" height="100" width="100">	
		</picture>
```
> Had bij de sdg's niet de huidige height en width aangegeven, omdat deze afbeeldingen te groot eruit zagen bij alleen de html.
 Ik heb dit wel gedaan bij het dashboard met het company logo.

# View transitions
Was daar nog niet aan toegekomen, ik ga dit bij de volgende sprint zeker doen.

