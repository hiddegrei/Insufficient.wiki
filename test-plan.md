# Test plan

## Risk analysis:
* -We zijn niet in staat om een fysieke fles te maken die bijhoudt hoeveel je drinkt, hierdoor kan het dus zijn dat we uiteindelijk alleen een app maken.
* -We hebben niet genoeg mensen in ons team om tegelijkertijd een app en een fles te maken.
* -Als gebruiker maak je een account aan, dit kan anoniem. We verwerken geen gevoelige data, zoals adressen. Als gebruiker kan je je vrienden uitnodigen in de app, dus je account naam is bekend bij je vrienden. 
* -Requirements worden constant toegevoegd of aangepast waardoor het project langer duurt.
* -De app slaat niet al het water inname per dag op, hierdoor kan een gebruiker niet terug kijken in zijn geschiedenis wanneer hij/zij teveel of te weinig dronk.
* -Een gebruiker kan de water inname van een dag aanpassen die al geweest is, hierdoor kan een gebruiker zijn water inname manipuleren. 
* -We maken in eerste instantie een app die 1000 dagelijkse gebruikers aan kan. We moeten er dus voor zorgen dat de server en de database genoeg request aankan. 
* -Gebruikers zullen elke dag in de app invoeren hoeveel ze gedronken hebben, het moet dus mogelijk zijn om de water inname op elk moment aan te kunnen passen in de database. Ook moet aan het einde van de dag de waterinname voor die dag worden vast gezet en opgeslagen en de water inname voor de nieuwe dag moet op 0 gezet worden. 
* -Veiligheids risico’s kunnen worden vast gesteld door verschillenden dingen te proberen in de app, bijvoorbeeld de water inname aanpassen van een vriend. Ook kan geprobeerd worden om de water inname aan te passen van een dag in het verleden.

## Branching model
We gebruiken een release, master, feature en bugs branch. Er kunnen verschillende feature branches bestaan, wanneer een feature is afgerond kan deze, na toestemming van de lead developer, worden gemerged met de master branch. Een nieuwe release wordt gemerged met de release branch. Eventuele bugs worden opgelost in de bugs branch.


