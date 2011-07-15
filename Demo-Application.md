# Demo Application

## Dynamic Twitter Application

**Goal:** Show off ClojureScript. Pull in tweets on a certain hashtag and organizing them in a meaningful way by discovering things about the tweets based on the content.

**Features:**

* Build a network of people who tweet on a certain topic
  * Each node could be the twitter avatar
  * Nodes could be related (draw a line between?) if there is a mention or a retweet
  * Nodes could grow in size based on number of connections?
* Sidebar with most popular tweets
  * Show the five most popular tweets based on retweets/mentions
* Show history of the data
  * Display a timeline along the bottom
  * Scrub the timeline backwards to show each tweet as it is added

### Open Questions

* How to pull in tweets?
  * `goog.net.Jsonp`
    * http://lahosken.san-francisco.ca.us/frivolity/prog/closure_ffdemo/
  * We pull in tweets, remember the last one we saw, and call somebody's function with data if we see anything new
    * agents would be nice for this
      * timeline?
        * atom + our own timeline data structure
        * tweet consumer/plugin responsibility to store historical data?

## Comments