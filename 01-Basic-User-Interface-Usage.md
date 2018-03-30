# A Note on Performance
BattleDrome is a bit unique, as such there are some different behaviors to what we would normally expect in a web application. (specifically due to the blockchain being involved in EVERY interaction, **there is no "webserver" doing anything except for serving basic HTML/CSS/JS files**)

In addition it's an Alpha, as such the UI was not a top priority. Smooth 100% top-notch UI/UX design was simply not something we wanted to focus on, preferring to get the underlying core mechanics and back-end working first.

The UI was meant to be "good enough" to service the Alpha, and relatively easy to improve upon going forward.

This means there are some minor considerations on the speed of things, and how it works we need our players/users to be aware of:

## "Reads" vs "Writes"
Basically everything you do can be classified into "reads" (something that reads information or data from the blockchain, such as viewing the name of a warrior, or attributes, etc) and "writes" which is where you take any action that results in a change on the back-end (creating something new, buying something, upgrading something, changing a value, practicing, joining events, etc).

### Reads
Reads do not require an actual "transaction" to happen. They simply read data from the Web3 API in order to populate the values in the Javascript based front-end. However these types of interactions still suffer from a few performance issues:

#### Drizzle
Currently there isn't an easy way to support metamask and the Drizzle Framework. What Drizzle gives us is the ability to asynchronously subscribe to updates from the blockchain, updating individual items as they change in the UI. This provides a much more smooth experience. Unfortunately due to some challenges with Web3 1.0 and Metamask this is not yet possible.

#### Structs & Tuples Oh My!
Currently the ability to process "Tuples" coming back from web3 in the javascript front-end is not possible. As a result returning "Structs" of data (batches of multiple variables grouped together) in a single call is difficult/challenging. 

This is supported in Solidity, and is coming in Web3, the other components (including Truffle) need to also support it along the way. This will likely come before the beta is released.

What this gives us is important, it lets us read ALL of the properties of a warrior for example, in a single call to the Web3 API. This coupled with subscription based updates means less data going to and from the API, and more importantly far less calls, and lower latency. This speeds up the UI making it feel snappier.

For example right now we have to make several independent calls to the API to get each warrior attribute, for each warrior, in a potentially long list. Each time we do this we may have to wait a bit to ensure the data is correctly processed (or we get odd errors, like skin/hair not rendering etc).

Our hope is that both of the above issues will be addressed before we roll the Beta out, and we will have the opportunity to port some of our existing code to leverage these new and exciting capabilities to greatly improve the BattleDrome user experience.

### Writes
Writes on the other hand do require an actual transaction. These will pop up Metamask (or your browser plugin of choice) to confirm the transaction details. They will cost gas. Etc. But most importantly, they will take time to complete, as they require at least a single network confirmation of the transaction (which can only happen at the **EARLIEST** in the next block, which is **AT LEAST** 10-15 seconds away usually).

In addition you should be conscious of the gas prices being set. It's important to set low gas prices to keep the transactions affordable, only pay larger gas prices if you absolutely need the transaction to happen fast. 

# Cards
The BattleDrome UI is made up around a concept of "Cards". The Cards hold key information on their front, and methods of interacting with them on the back.

## Flipping Cards
Each card will have a small flip icon in the top right corner. Simply click this icon to flip the card over to access it's other side. 

The general convention is that the front of the card is used for general status/display information, and the back of the card houses the various ways to interact and make changes that affect the object on the card.

# Cache & Updates
Because the BattleDrome application is 100% decentralized, it is purely a collection of client-side HTML, Javascript, and CSS files, combined with some data files (JSON) which define the ethereum smart contracts that will serve as the back-end.

When we roll out an update (which we will do periodically during the alpha), the result will be that your browsers cache may hold outdated versions of these files.

If you encounter any kind of wierd behavior, please following the below steps:
1. Write down exactly what you have encountered, take screenshots, note the warrior, their attributes, weapon and armor types, what was happening at the time, and the most recent successful change you made.
2. In Metamask, go to settings and Reset Account (this will reset metamask's internal cache of transaction history, etc)
3. Flush the browser cache
4. Close the browser entirely
5. Re-open the browser, and open http://app.battledrome.io
6. Unlock metamask (or recover from recovery phrase if needed).
7. Attempt to re-create the issue, see if it's gone away
8. Report the issue here on Github in the issues section: 