# Schetsen 

Sitemap:

In deze sitemap is te zien welke routes we nodig hebben voor onze webiste. 

[Naamloos 15.pdf](https://github.com/user-attachments/files/15735459/Naamloos.15.pdf)


Wireflow:

Ook heb ik nog een wireflow gemaakt, hier is per stap op de site te zien wat er gebeurd en op welke pagina je zit. 




[Naamloos 12.pdf](https://github.com/user-attachments/files/15737415/Naamloos.12.pdf)


<img height="500" alt="Scherm­afbeelding 2024-06-14 om 10 11 39" src="https://github.com/DamianR2004/proof-of-concept/assets/144007686/499bc6e9-33e0-4d21-9ab5-b8241af392fb">
<img width="500" alt="Scherm­afbeelding 2024-06-14 om 10 10 45" src="https://github.com/DamianR2004/proof-of-concept/assets/144007686/ba71824c-1b6f-40c1-99b9-fcdd953a0b49">
<img width="500" alt="Scherm­afbeelding 2024-06-14 om 10 09 59" src="https://github.com/DamianR2004/proof-of-concept/assets/144007686/b083c95f-4c8b-4550-96d5-92577bd259fe">


Wireframe: 

In dit wireframe is te zien hoe deze webiste in elkaar gaat zitten. Op de eerste foto heb ik mijn sidebar gemaakt. Hierin is te kiezen naar welke pagina je wilt dit zijn:

Dashboard: hier is het algemene dashboard te zien. Op deze pagina staan de 3 verschillende statistieken die we uit de hygraph api hebben gekregen. 

Employees:

Op deze pagina is het mogelijk om per medewerker de statistieken te zien. Ook is het nog mogelijk om te filteren op bijvoorbeeld naam, productiviteit en ziektedagen. In de tweede filter is het ook mogelijk om dit per team te doen. Tenslotte wil ik ook nog een searchbar maken.

Ook is er in dit menu nog de optie om te wisselen tussen dark en lightmode. 



# Bouwen

## Gebruik van Chart.js en data ophalen uit de hygraph API

Voor deze opdracht moeten we gebruik maken van een nieuwe API. Dit is hygraph en werkt toch anders dan Directus. Zo moeten we door middel van een Apollo Explorer queries schrijven in het server.js bestand. Daarmee kunnen we de data terug zetten in een EJS bestand.

Hieronder heb ik neergezet hoe dit is gedaan:

```

const token = 'Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImdjbXMtbWFpbi1wcm9kdWN0aW9uIn0.eyJ2ZXJzaW9uIjozLCJpYXQiOjE3MTczNjA5NDksImF1ZCI6WyJodHRwczovL2FwaS1ldS1jZW50cmFsLTEtc2hhcmVkLWV1YzEtMDIuaHlncmFwaC5jb20vdjIvY2x2dzc2ejd0MDBhcTA3dXphaWpmdDEzbi9tYXN0ZXIiLCJtYW5hZ2VtZW50LW5leHQuZ3JhcGhjbXMuY29tIl0sImlzcyI6Imh0dHBzOi8vbWFuYWdlbWVudC1ldS1jZW50cmFsLTEtc2hhcmVkLWV1YzEtMDIuaHlncmFwaC5jb20vIiwic3ViIjoiMDFlZTdhYmQtMGNiOC00ZDU2LTk2Y2ItNDhjNmY4MDJiMjBjIiwianRpIjoiY2x3eTBkOTZxMWpyczA3dzFocTZrY3pjZSJ9.qTeHq3SwGyH8maPdaYCtb68VGecAPOWMZEzJpezo0fxzBEzKHI0IecdSRRXskqYYT3qbkgMqTus9gQF_smxkTK2BMCpm8X62q0U2oTYGGYY6YphO7jxDK2nSk_N_sbx48NvpQCMUpkv3tH_A7je-gHXnROdzgqJFUrbEYsm5kI-Trqey3DsCKaW_HVKC59WsISXjkKirQkPWNpprDh_YKp8HepvN3g8UhHz4agrOlEDZRt0W9PG1OlSYTnOUOsuVHIyJbBiBE9xETCzso52OKRGY3Kt94xXo-9QhCpzvm9fXw2Ueee4g4av15UtoyG8pVoEG8Efbo43pZTdcFkdZMIs9e357CEQ-QmyPQi8yYFvXVr_gS1hPyNr79Da-7bnp_Yh-9QzbohdCkRtKDx3A_xmznVF2ub-Qwkg52VAF7uKP4AeKaQyqbzFwqK-pyZ8QtiPU98Rf8bHb20KaOJvx9OQqbkFll8zessoTa9xR2-0EuafRo9ZIcjPKjje4lklpSvRfVmsCfvPRF707TLHhPwuHwrsUNEZdeS4zhpxDanVqekMq78UkfCVHra1ADltt9s5-kBbMP59vajiwS8-aasLyF5giB-Rp-6wnKE6Xh7uqHw-tlIc5uvUpvhRsL1K4B14v9IlJrwF_9wlfdCho1U6GVk-bOyt-_3jKSkfyqAw' 

/* met deze token heb je toegang tot de api en haar data */


import { AwesomeGraphQLClient } from 'awesome-graphql-client'; /* nadat je de NPM package van GraphQl hebt gedownload moet je deze ook nog importeren in je server bestand */

const client = new AwesomeGraphQLClient({
  endpoint:'https://eu-central-1-shared-euc1-02.cdn.hygraph.com/content/clvw76z7t00aq07uzaijft13n/master',  /* dit is het endpoint van onze api */
  fetch,
  headers: {
    Authorization: `Bearer ${token}`, /* hier moet je de token invullen, door middel van een variabele staat hier kortere code */
  },
});


app.get('/', async function(request, response) {
    const employee = `{
        employees {
          sickdays
          name
          id
        }
      }`;
      const team = `{
        teams {
          name
          productivity
          employees {
            sickdays
            cupsOfCoffee
          }
        }
      }`;
    const {employees} = await client.request(employee);
    const {teams} = await client.request(team); 
    
      /* hier moet je de query elementen omzetten in een variabele */

    response.render('index', {employees, teams});    
   /* hiermee kan je de data van employees en teams brengen naar je index.ejs bestand */
});

```

Daarna heb ik door middel van chart.js grafieken gemaakt. Alleen moest onze data er nog in staan. Normaal is het handig om dit met een foreach te doen maar nu is dit gedaan met een map array. De map functie zorgt ervoor dat je een hele nieuwe array terugkrijgt. 

```

  <div class="box">
    <canvas id="ProductivityChart"  data-datasets="<%= teams.map(function(team) { return team.productivity }) %>" data-labels="<%= teams.map(function(team) { return team.name }) %>"></canvas>
  </div>

/* Met dit stukje code vraag je aan de teams data of je de productivity en naam terug kan krijgen. 


```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map

Om de data in deze chart.js grafieken te krijgen moest ik dit ook nog aanpassen. Omdat hierboven van de data een variabele is gemaakt kan je deze weer makkelijk oproepen. Een probleem waar ik nog tegenaan liep was dat er per letter van de teams een nieuwe lijn in de grafiek kwam. Hiervoor heb ik 'split' gebruikt binnen javascript. Hiermee kan je kiezen wanneer er een nieuwe array moet worden aangemaakt. dit heb ik gedaan op de komma.

Hieronder heb ik mijn code staan:


```
const sickdays = document.getElementById('SickdaysChart');
if (sickdays) {
    const labels = sickdays.dataset.labels.split(',') // met split is het mogelijk om een nieuwe array aan te maken als een bepaald character voorkomt
    const sickdaysdata = sickdays.dataset.sickdaysdata.split(',')
    
    new Chart(sickdays, {
      type: 'bar',
      data: { 
        labels: labels,
        datasets: [{
          label: 'Ziektedagen',
          data: sickdaysdata,
          borderWidth: 1,
          backgroundColor: [
            'rgb(159, 199, 152)',
            'rgb(243, 234, 156)',
            'rgb(164, 200, 233)',
            
          ]
      }]
      },
      options: {
        responsive: true
        }
      
    });
}

```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split




## Navigatiebar





# Testen


## User test 

Voor de user-test wil ik de gebruiker 2 verschillende dingen laten uittesten.

Scenario:

Pieter wilt graag de statistieken van de verschillende teams zien. Hiermee krijt hij meer inzicht wat er goed gaat binnen de teams en wat nog minder. Ook wilt hij per medewerker zien wat ze hebben gedaan. Ook wilt hij graag dat je makkelijk naar een medewerker toe kan.






## DOD

 * Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je werk gedocumenteerd in de Readme en Wiki
 * Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
 * Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet  bouwen
 * Je toont aan dat je in de bouwfase verschillende methoden en technieken hebt ingezet om het ontwerp te realiseren
 * Je toont aan dat je in de integratiefase verschillende methoden en technieken hebt ingezet om je website live te zetten
 * Je toont aan dat je in de testfase verschillende methoden en technieken hebt ingezet om het ontwerp te testen en verbeteren
 * De code staat op Github en heeft een live url