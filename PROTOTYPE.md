# API Description
We use two different APIs to support our services. 
* NHS API
* * The NHS API is a free tool developed by Britain's National Health Service. We use this API to gather relevant information about a drug the user looks up.
* * When given the name of a drug the API returns a Json object; embedded in it is the relevant information such as side effects, key facts, who can/can't use the drug, etc.
* * The information is a single String of html; for information relevant to the page's state we do need to extract it, for information just for display we inject classes/styling using Jquery. 

* Rxclass API
* * The Rxclass API is developed by the United States' National Institute of Health
* * The Rxclass API is used for translating the brand name of a drug into its concept (active ingredient) name in order to get the most relevant information to the user
* * * It is also necessary to use the concept name because brand names can vary between countries and in order to use the NHS API properly we need everything to be in terms of the concept names
* * This API is also used for mapping diseases to drugs that treat it
* * * This way, a user can search the name of a disease to get possible drug treatments


# Example Queries

# Heroku Link