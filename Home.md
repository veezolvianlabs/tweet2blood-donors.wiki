Welcome to the tweet2blood-donors wiki!
       This project filters the tweets asking for "blood needed" and then, it reply & tag the blood banks'/donors' tweet id.

Example:
   If @someone as follows, "need O+ blood urgently in Chennai, Contact +91 7299862114", then, this app will reply as follows
and, this will tweets as follows
  "@Someone @BloodDonorsIn need O+ blood urgently in Chennai, Contact +91 7299862114".

Software Required:
   Python   
   Redis
   tweepy   
   
High level Design.
  1. A daemon listens to Twitter streaming with filter keywords like "need blood", "urgently required blood" with location filter. as soon as it receives the tweet, it will put this into Redis.
  2. A daemon which listens to redis queue and get the tweet and get the bloodbank's tweet id and then it will post in twitter.

Contributors are Welcome!


