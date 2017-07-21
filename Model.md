# Model

In this section we do some work with [mongoose](http://mongoosejs.com/index.html). its an [ODM](https://stackoverflow.com/questions/12261866/what-is-the-difference-between-an-orm-and-an-odm) for mongoDB.
	
	var mongoose = require("mongoose");
	
	var ScoreSchema = new mongoose.Schema({
	    username:String,
	    score:Number
	});
	
To define a table in mongo we define a [shcema](http://mongoosejs.com/docs/guide.html). then we define a model in order to be able to work with this document collections (e.g. we had _findOne_ function on score model).

	var scoreModel = mongoose.model("Score", ScoreSchema);
	module.exports = scoreModel;

And then put this file _socre.js_ in models directory