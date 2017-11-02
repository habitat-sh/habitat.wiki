Modifying the search responses for the habitat.sh website is not as arcane a process as it might seem.
To start you'll need a Swiftype account associated with the Chef corporate account. What this means is that (at least currently) outside maintainers cannot modify the search engine.

### Login
First hit the [login url](https://app.swiftype.com/login) and enter your credentials. It doesnt appear that at the time of writing this doc we have SSO turned on for swiftype so you'll need to punch your credentials in manually.

### Sites
Several of the Chef websites are now using Swiftype for search so on login you'll be presented with a list of sites. Select the `habitat.sh` page grouping.

### Dashboard
From the dashboard there a couple things specifically you'll want to take note of

  - **Search Preview**  
    _Returns the actual values a user will see if they were to search the same string on the live website. Super useful for testing any changes or tweaks you are making._
  - **Metrics**  
    _Both metrics pages (Analytics and Insights) are valuable for bubbling up failures in site search. If a common search string is not providing any useful documentation these pages will help to expose that and enable us to make tweaks._
  - **Customize**
    _A majority of any changes to the search responses are performed on these pages._
    - **Result rankings**: 
      _The result rankings page is the page in which you modify the order or results a specific query returns. As most queries will return a list of results, this allows us to manually specify the order in which things get exposed to the user._
    - **Synonyms**: 
      _Lets the  administrator specify groups of words that will be treated as equivalencies for the purpose of search. Can be used to glob typos to enable users to get appropriate information back even when a poorly constructed query is passed._
  - **Manage**  
    _The `Content` page allows you to select pages to use a specific search schema vs. another page. We currently do not have any custom Search Schemas in use but going forward it might be a thorough way of maximizing our search efficiency._
### Changing Search 
There are a few ways to make changes to the search results.
  - **Tweaking Result Ranks**  
    Making changes to the results rank will probably be the most commonly made change to the search responses. Effectively, enter the search query you'd expect to see responses for. If no response fulfills the query in the way you would expect simply click `ADD A RESULT` and type in the link to the page you'd like added to the list. If the link you expect IS available in the list you can drag the item up or down the list to determine the order the responses will be returned in.

** At the time of writing this swiftype does not allow you to specify anchors or links/sections with meta-tags as content returned by search, only full pages. **

  - **Setting Synonyms**  
  Setting synonyms is the second most common tweak to search results. Setting a synonym will create a logical group for any provided strings. If any of the strings in the group are searched, the responses will be the same. This allows us to do things like more intelligently return search results when user input is malformed. For example an alias of `stiduo` could be added for `studio` that might provide a user who typo's their input a legitimate search result

  - **Jquery and Schemas**  
  I've found that the site indexing Swiftype provides to be pretty thorough with regards to page sections/content yet the response items/curation features are fairly lacking. If you should feel as though a page is _not_ getting indexed in the most effective manner then jquery or a custom schema can be used to tweak the indexed content returned by the crawler. For more documentation on this check [here](https://swiftype.com/documentation/content_inclusion_exclusion) or [here](https://swiftype.com/documentation/tutorials/jquery)