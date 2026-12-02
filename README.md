# Collaborative Filtering: User Based and Item Based

Two recommender approaches on the same dataset, written from scratch with
pandas rather than a library, to show what each one is actually doing.

**Data.** MovieLens: films and user ratings.

**Approach.**

*User based.* Build the user by film rating matrix, drop rarely rated films so
the correlations mean something, then correlate every user with every other
user. For a given user, take the users above a 0.65 correlation threshold,
weight their ratings by how similar they are, and recommend what they liked.

*Item based.* Take one film and correlate its rating vector with every other
film, so the recommendation comes from how films are rated together rather
than from who rated them.

**The difference.** User based asks "who is like you, and what did they
watch?" and item based asks "what gets watched alongside this?". User based
adapts to one person's taste but needs enough neighbours to work; item based
is stable and works for a new user, but recommends the same thing to everyone
looking at the same film.

**Run it.** Put `movie.csv` and `rating.csv` in `data/` and open
`collaborative_filtering.ipynb`. Requires pandas.
