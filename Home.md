Welcome to the portfolioWebsite wiki!

flask sample - sql alchemy join - from https://stackoverflow.com/questions/27900018/flask-sqlalchemy-query-join-relational-tables
userList = users.query.join(friendships, users.id==friendships.user_id).add_columns(users.userId, users.name, users.email, friends.userId, friendId).filter(users.id == friendships.friend_id).filter(friendships.user_id == userID).paginate(page, 1, False)