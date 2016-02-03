Welcome to the tweet2blood-donors wiki!
       This project filters the tweets asking for "blood needed" and then, it reply & tag the blood banks'/donors' tweet id.

Example:
   If @someone tweets as follows, "Need O+ blood urgently in Chennai, Contact +91 7299862114", then, this app will listen to it and it will reply a tweet as follows.

  "@Someone @BloodDonorsIn need O+ blood urgently in Chennai, Contact +91 7299862114".

Software Required:
   Python   
   Redis
   tweepy   
   
High level Design.
  1. A daemon listens to Twitter streaming with filter keywords like "need blood", "urgently required blood" with location filter. as soon as it receives the tweet, it will put the tweet and meta data into Redis queue.
  2. A daemon which listens to redis queue and get the tweet and process it, and reply back along with  the bloodbank's id.

Contributors are Welcome!