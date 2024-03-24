## Ages (/text/ages)
Each age consist of two XML sheets belonging to it - the deck and the entities.
These two files are named like this:
- DECK-TECHAGEX
- TECHAGEX-Entities
with X being either a number or number_name.

To add a new age to the game following has to be done
```c#
string deckTechAgeText;
string techAgeEntitiesText;
var newAge = new ADeckContainer();
newAge.Source = new TextAsset(deckTechAgeText);
newAge.Entities = new TextAsset(techAgeEntitiesText);
newAge.Load();
```

To modify an axisting age following has to be done
```c#
ADeck deck = ADeckManager.Instance.GetDeck("deckName");
// apply changes to deck
foreach (ACard acard in deck.Definition)
{
	acard.CardTags.UpdateTags();
}
// entities are a bit harder to change
foreach (var entry in AEntityInfoManager.Instance.Entries){
	string id = entry.ID;
	if (id == "toBeModedId"){
		// apply changes to entry
	}
}

```