# Unusal words and synonyms exercise
## Goal
Create a dashboard that surfaces the 100 most "unusual words" found in Auth0 articles and let users find their synonyms.

## Plan
### M0: Basic setup
1. Setup project with known tech
  - Hapi, React, Redux, Mocha, Enzyme, Heroku, CircleCI

### M1: What's the word
1. Setup proxy for fetching article API content
1. Parse out article titles into words
1. Serve ranked list of "unusual" words

### M2: Getting synonymous
1. Setup interaction for fetching synonyms
1. Get synonyms for "unusual" words
1. Display synonyms

### M3: Make it purty
1. Implement branding and visual language from [styleguide](http://styleguide.auth0.com) into app

### M4: It's not unusual... 
1. Define "unusual"
1. Analyze words for "unusualness"

### M5: Perf matters
- Minify assets
- Compression headers on server
- Cache headers on server
- Cache articles from api
- Store latest version of state and check for freshness
  - could move synonym fetch to server and cache there, but might as well move whole redux server side then and just use WS to sync

## Techniques
- Roughly TDD
  - definitely for redux state tree and actions
  - likely test afterwards for react components
- Pull requests with code reviews
- CI and CD

## Data flow
1. User requests dashboard
1. Server requests articles from API
1. Server responds to user with app chrome (e.g., header, footer, page structure) and throbber letting user know system is processing
1. Client opens up web socket with server
1. Articles API responds to server
1. Server parses, determines, and displays "unusual" words
1. Server returns articles to client via web socket 
1. User clicks on word to see synonym
1. Client requests synonyms for unsual words from bing
1. Bing responds with synonyms of unusual word to client
1. Client displays synonyms

## Questions
### What is an "unusual" word?
So for “unusual” words, what i was meaning was basically anything to do with identity. however, the question becomes how to find those words. there are probably a few ways to filter out “common” words and then only use the set of uncommon ones, Also, i was thinking for simplicity of the exercise you can probably use only the titles of the articles. you probably dont need to use the full body. its the same problem, just a smaller data set

### How often does this update?
i would say you only need to refresh once per day

### What is the end goal of this dashboard?
to be honest i’m not sure exactly. I kind of stumbled upon this API while looking for something fun for your exercise. I do think that there are two likely scenarios:

1) helping us to provide better results in our docs search - we could offer suggestions for words,etc.
2) Help our team of tech writers pick out better alternate words while they are writing an article

1 is probably my preferred scenario since its automated, however you obviously dont need to implement something in our product which is why i figured showing the words on a dashboard would be a good exercise. it also will help us learn about the capabilities

### Are there any performance requirements?
nothing specific, use your judgement

### Can the repo for this project be public?
Yes

### Polymorphic or SPA?
Up to you

### Is there value in an incremental display of content?
I wouldnt think so. i would think this would be a job that runs at night

*Throttling or other access concerns of either API?*
For our API not really anything to worry about, its public - the CORS thing is the only thing. For the other API, I am pretty sure their free tier is more than enough for this project