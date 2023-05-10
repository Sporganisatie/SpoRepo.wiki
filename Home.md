# Week voor Giro start MVP:
## UI
- [x] Clean landing page 
    - [x] routing naar login of home page
    - [x] homepage Button om huidige race te joinen
    - [x] Redirect naar huidige race
- [x] Team selection
    - [x] All riders
        - [x] Lijst met renners
        - [x] Sorting
        - [x] Filter
        - [x] Rider properties
        - [x] remove button
        - [x] add button
        - [x] selectable requirements
    - [x] Current team
        - [x] Rider info
        - [x] remove button
    - [x] go to stage 1
- [x] Stage selection
    - [x] back to team selection
    - [x] stage navigation
    - [x] current team
        - [x] rider info
        - [x] add button
        - [x] max 9 check
        - [x] uitgevallen renners
    - [x] starttijd
    - [ ] (profielen)
- [x] budgetswitch



## Backend
- [x] deelname endpoints
    - [x] get deelname status
    - [x] add deelname (budget en gewoon voor ons 4)
- [x] teamselection verwijder renners ook uit etappe opstellingen
- [x] stage selection endpoints
    - [x] get team
    - [x] add
    - [x] remove
    - [x] add kopman
    - [x] remove kopman
- [ ] Race data invullen
    - [X] budget
    - [X] etappes met type
    - [X] etappe 1 starttijd
    - [ ] profiel etappe 1

# Giro start MVP:
## UI
- [x] stage result
    - [x] poule table
    - [ ] results
    - [x] team results
    - [ ] (team comparison popup all)
    - [ ] (team comparison pop up per player)
    - [ ] (auto update)
- [ ] Stage selection
    - [ ] klassementen top 5
        - [ ] highlight renners

## Backend
- [x] ophalen uitslag
    - [x] (automatisch ophalen)
- [ ] stage result endpoints
    - [x] get team results
    - [ ] get renners uitslagen
    - [x] get poule resuls
    - [ ] (team comparison 1v1)
    - [x] (team comparison all)
- [ ] stage selection endpoints
    - [ ] get klassementen
- [ ] Race data invullen
    - [x] etappe starttijden
    - [ ] etappe profielen
- [x] blokkeer teamselection calls