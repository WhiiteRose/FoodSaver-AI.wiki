# FAQ

## Why does setting `VITE_OPENAI_API_KEY` not change behavior?

In the current codebase, recipes are generated with a local mock function.
There is no active OpenAI API call yet.

## Where is my data stored?

Data is stored in browser `localStorage` under the `foodItems` key.
There is no server-side sync in the current version.

## How do I reset my data?

Option 1:
- clear `localStorage` in browser DevTools

Option 2:
- delete items one by one in the UI

## Why can I not generate a recipe?

Recipe generation is disabled until at least one ingredient is selected.
Make sure you have active pantry items and check one or more ingredients.

## Are expired items removed automatically?

No. Items remain until they are manually deleted or marked as consumed.

## Can I use the app offline?

Partially yes.
The current logic is local and persists in `localStorage`.
Future external API integrations will require internet access.
