Welcome to the Lart-1100 wiki!

Here is where we will document all of the Typescript classes, models, and everything else.
# Overview: 

This project is a decision-based simulator game that will help incoming freshmen at Anderson university learn about the different consequences of different situations they may encounter at school.

By selecting your major at the beginning you will receive questions that are tailored to you as well as questions that apply to most people.

There are different stats that you need to balance and keep as high as you can when playing the game. Every question you answer can help or hurt your stats in some way. the stats include integrity, intelligence, and Popularity.

Freetime and money are also variables you will have to balance. Freetime is used to study and work to gain more money and intelligence.

Working you receive a typing test. The faster you type the prompt the more money you receive. If you copy and paste the prompt we can tell by checking your clipboard for the same text and you will be caught cheating.

Studying you receive a word scramble. unscramble it in few enough attempts to receive more intelligence. There is a cheat button that gives you a sneak peek of the word that is blurred and slowly gets less blurred. hold it too long however and you will get caught cheating.

Do not get caught cheating twice or you will fail the game.



# Models:

## Questions

```typescript
 {
    "Random": {
        "R1": {
            "title": "Did you come to college with a girlfriend?",
            "description": "",
            "type": "twoChoice",
            "options": [
                {
                    "name": "No",
                    "effectedStat": ["intelligence", "integrity"],
                    "effectAmount": ["+10", "-15"]
                },
                {
                    "name": "Yes",
                    "effectedStat": ["intelligence", "popularity"],
                    "effectAmount": ["-10", "+15"]
                }
            ]
        },
```
> "Random" is the style of question it is the type of question. There is also ComputerScience, Nursing, Business, and Education. Will load half random questions, and half specified major questions.

> "R1" needs to be a unique question name. The format used is the first letter of style and the number for the question

> "title": "The question you want to ask"

> "description":"A description to explain the question (if needed)"

> "type": "twoChoice" the number of answers available can vary you can use twoChoice, threeCoice, fourChoice.

> "options":[{the answers in the order you want them.}]

> "name: "name of answer" usually Yes No, but can be anything

> "effectStat":["statname"]. Use the stat you want to be effected in order. you can effect money, freetime, integrity, and popularity.

> "effectAmmount":["+-any number"] use + or minus and your desired amount to effect stats. must use in same order as "effectStat"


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
