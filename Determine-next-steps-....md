**First off**, I don't know the first thing about python apps but this was quick and dirty and I wanted to kick the tires on some IBM Cloud stuff. The CICD is working pretty slick and took minimal effort. 

**Secondly**, the Strava API is pretty limiting unless we have participants authorize this service/app. 
* If we want to roll with just public access we'll only be able to see some summary data like I've done on the HOP Results page using the [Get Segment Leaderboard](https://developers.strava.com/docs/reference/#api-Segments-getLeaderboardBySegmentId) API which is super basic; peep the date_range options for example.
* If we we want to do something better we'll need peeps to auth this service. I have some rough code in there which handles the OAuth ceremony and persists the users info/tokens to a Cloudant db. With those, we can access full activity details for every person and gather much more details for the results, etc.

**Third**, there are better ways to invoke Strava API than just using the plain `requests` lib. I see a couple different python strava libs out there, probably worth picking one and swapping in now.

**Fourth**, it's probably best if we generate the segment results and aggregate total time to start with. It also needs to make sure that the athlete performed the HOP segment for their segment data to count. Building on that we could perhaps do some cool charting stuff or week-to-week tracking, who knows. We may need to persist the results.  

**Finally**, apparently this problem has already been solved in a really elegant way. It was so nice that Strava shut him down for C&D. 😄 https://github.com/slashdotdash/segment-challenge 