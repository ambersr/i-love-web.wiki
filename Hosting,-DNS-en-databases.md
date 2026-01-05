# Hosting, DNS en databases

## Wat is een domeinnaam?
- Een zin wat gekoppeld is aan een IP adres
- Instellingen in DNS server om te koppelen
- https://www.transip.nl/ voor een domeinnaam

## Custom name aan Github hosting koppelen
- Type= A (omdat het een secundaire name is)
- Type= CNAME -> github.io...
- Settings -> pages -> add domain
- Repository aanmaken met de naam bijv. `amberschalker.nl`
- In settings van de repository 'deploy from a branch' en van de main root + domainnaam invullen
- Simpele hosting 

## Custom name aan Netlify hosting koppelen
- Netlify heeft een CDN -> zorgt ervoor dat er altijd een versie gecached wordt waardoor de pagina toch geladen wordt.
- Domain management -> add domain alias
