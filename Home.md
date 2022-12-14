Welcome to the Lart-1100 wiki!

Here is where we will document all of the Typescript classes, models, and everything else.
# Overview: 
This project is a 

# Models:

## Player
> The main player object that holds information about current karma points and all stats
> ### Properties
>> Below is the interface describing the player properties
>> ```typescript
>> IPlayer {
>>    year: number,
>>   major: string,
>>    intelligence: number,
>>    integrity: number,
>>    popularity: number,
>>    freeTime: number,
>>    freeTimePerQuestion: number,
>>    money: number,
>>    choiceLoader: ChoiceLoader,
>>    timesCaught: number
>> }
>> ```
> ### Functions
>
>>`updateKarma(karma: string, amountChange: number)` 
>>> update the players karma based on the amount change <br/>
>>> Returns `Player` with new karma
>>> <br/>
>>
>> `setPopularity(amountChange: number)` <br/>
>> `setIntelligence(amountChange: number)` <br/>
>> `setIntegrity(amountChange: number)`
>>> Updates their specific karma with the amount change <br/>
>>> Returns `Player` with new karma
>> <br/>
>>
>> `useMoney(amountChange: number)` <br/>
>>> Returns `false` if the user does not have enough money, other wise `Player` with new stats
>> <br/>
>>
>> `addMoney(amountChnage: number)` <br/>
>>> Returns `Player` with new stats regardless of current money value (can be negative)
>> <br/>
>>
>> `useFreeTime(hours: number)` <br/>
>>> returns `false` if the user does not have enough free time or `hours` would cause the hours to drop below 0 <br/>
>>> returns `Player` with the new stats
>> <br/>
>>
>> `getChoice()` <br/>
>>> returns a `Choice` from the `ChoiceLoader`
>> <br/>
>>
>> `newChoice()` <br/>
>>> updates the `ChoiceLoader` with a new choice and saves the current player to local storage <br/>
>>> void
>> <br/>
>>
>> `addFreeTime()` <br/>
>>> adds the amount of free time from `freeTimePerQuestion` to the current player <br/>
>>> returns `Player` with the updated stats
>> <br/>
>>
>> `caught()` <br/>
>>> updates player caught count, 2 means you are expelled and lose <br/>
>>> returns `Player` with the updated caught count
>> <br/>
>>
>> `year()` <br/>
>>> gets the current year as a word, 1 -> Freshman, 4-> Senior <br/>
>>> returns the string of the current year
>> <br/>
>>
>> `saveToLocalStorage()` <br/>
>>> saves the current user to local storage
>>> void
