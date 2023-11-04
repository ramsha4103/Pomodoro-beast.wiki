Welcome to the Pomodoro-beast wiki!

## Section 1: Explaining the problem

Last summer, I read a book on how to use the pomodoro technique correctly. Pomodoro is a productivity technique that helps you divide your work time into focused work and breaks, while you eradicate distractions and maintain a laser-like focus on your work. You start with a 25 minutes of focused working with no distractions, and then follow it with 5 minutes of break and then do that again. I love using pomodoros whenever I am working. Any piece of work I have ever created since then was likely done while I had my small timer on, towards the right of my computer, counting down the minutes and seconds until my next break.

Another important aspect of using pomodoros, is keeping track of them. You typically have a list of tasks that you want to accomplish within a time frame, you estimate how many pomodoros (or 25 minute chunks of work) it will take you to do them and then you complete your task and see how many pomodoros it actually took you to finish it. This is how that looks like for me:
<img width="1101" alt="Screenshot 2023-11-04 at 5 05 08 PM" src="https://github.com/ramsha4103/Pomodoro-beast/assets/116817887/7a9f13d5-c010-4806-ae1c-0820cc445383">

One problem I run into a lot is that I grossly underestimate how long it will take me to do a certain task. Many tasks take a lot more pomodoros than I anticipate, some less, so I wondered if I could design a machine learning algorithm that can analyze my estimates and actual pomodoros, and then be able to accurately predict how many pomodoros it will take me to actually do a certain task based on how many I estimate.

## Section 2: Explaining the data

Since all my data was in the form of tomato emojis on a notion chart, it would've been quite complicated to export it and convert it to numerical data. Although there are python libraries that can help incorporate emojis in your code like pythonji. I only have 15 data points, which means that it is doable and much easier to export them into python manually, which I did in a list of lists. Then when plotting them, I broke the list of lists into two lists, one for the x values in the data and another for the y values. The reason why I decided on a list was because it was exceptionally important my data was ordered, since each x value is linked to a y value and if they were jumbled then my data would be meaningless. Lists also allow duplicate values which was important since my data does have duplicate values which is helpful for making stronger predictions. It is also convenient that a list is changeable, since it would help me add more data points in the future and make my predictions better. 


The first plot is a plot of my last 15 pomodoros. On the x-axis we have the estimated times and on the y-axis we have the actual times.

As mentioned above, I broke down my list of lists into two seperate lists for x and y values, and then I plotted them to get an idea of the data visually. The visualization was quite anti-climatic since we have a lot of repeating values. I made the data points transparent, by setting alpha to 0.5, so that the repetitions are more obvious. The data is discrete, which can make it harder to process, and it is repeating quite a lot as well which is not a bad things since that tells me that there is a regular pattern to how I estimate a pomodoro and how the actual number of pomodoros play out. 

## Section 3: Explaining my decisions

My data and goal, makes this a regression problem. We have two variables and we want to model a relationship between them in a way that makes it easier to predict one based on the other. 

Out of all the potential tools I could've used to solve this, I ended up deciding on a Regression Analysis and a Regression Tree. The reason I used these two methods, was because I wasn't sure if my data was linear or not and couldn't decide which one would give me more accurate reuslts. Other methods like Random forests, Support vector machines, and neural networks could also be used, and could potentially provide better results, but I don't have a lot of data points, which would undermine the use of these more complicated models since using these models would take a longer time, more processing and their effectiveness would be capped by the limited data. Thus the two chosen methods are adequate for the task at hand.

I analysed the results of my two models through mean absolute error and root mean squared error. 

I was also quite nervous about my limited data and felt like splitting it 80/20 for training and testing would make the dataset even smaller. So I utilized a cross-validation technique of LOOCV or Leave One Out Cross Validation to further check the robustness of my models. I avoided K-fold techniques cause they expect the data to be split into many 'sets' which I didn't want to do, given my limited data.

Once I was done, I wondered if my predictions and models could get even better if I seperated my data set into the tasks that I added another variable with binary values. 1 for if I genuinely enjoyed doing a task and 0 for the tasks that were chores. Thus I divided my data and then did both, the regression analysis and the regression tree on this split data set. I also made use of LOOCV as a cross-validation technique for both of these models as well. 


I start out in each part by fitting a good old descriptive regression to my data in the second plot just to see what it looked like. The task that would work best with the data and the goal would be a regression since I am trying to get a clear idea of how much I underestimate when assigning pomodoros to a task. Although the data is descrete, since Pomodoros are typically not divided, I decided to run the regression as if they were continuous and then round up to the nearest whole number when I get a good prediction model that predicts the number of pomodoros required for a task. 

## Section 4: Explaining the math:
1. **Linear Regression based on an 80/20 Split:**
   - Linear regression involves fitting a linear equation to the observed data. An 80/20 split indicates that 80% of the data is used for training the model, and the remaining 20% is used for testing its performance.
   - Formula: The formula for simple linear regression is \(Y = \beta_0 + \beta_1X + \epsilon\), where \(Y\) is the dependent variable, \(X\) is the independent variable, \(\beta_0\) and \(\beta_1\) are the regression coefficients, and \(\epsilon\) is the error term.

2. **Regression Trees based on an 80/20 Split:**
   - Regression trees involve partitioning the predictor space into distinct regions based on the values of the predictors. An 80/20 split implies that 80% of the data is used for training the regression tree, and the remaining 20% is used for testing the tree's performance.
   - Formula: The splitting criterion in this case involves measures of variance or mean squared error, to determine the optimal splits at each node.

3. **LOOCV (Leave-One-Out Cross-Validation):**
   - LOOCV is a method for assessing the performance of a model. It involves splitting the dataset into two parts, training and testing, where one data point is used for testing and the remaining points are used for training. This process is repeated for each data point, and the average error is computed.
   - Formula: The LOOCV error is computed as the average of the errors obtained from each run of the leave-one-out procedure.

4. **MAE (Mean Absolute Error):**
   - It measures the average of the absolute differences between predicted and actual values. It gives an idea of the magnitude of the error, without considering their direction.
   - Formula: \(MAE = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|\), where \(n\) is the number of data points, \(y_i\) is the actual value, and \(\hat{y}_i\) is the predicted value.

5. **RMSE (Root Mean Squared Error):**
   - It measures the square root of the average of the squared differences between predicted and actual values. It gives a relatively higher weight to large errors.
   - Formula: \(RMSE = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}\), where \(n\) is the number of data points, \(y_i\) is the actual value, and \(\hat{y}_i\) is the predicted value.

## Section 5: Adding more nuance:
After running the linear regression and logistic regression. I realized that I was not very happy with the results. I won't trust this model to rightly predict the number of pomodoros for me and that makes me sad.

To make this model better, I  decided that I am going to add another variable, that I expect to be helpful. The variable would indicate what kind of task am I assigning pomodoros for, is it a task I am genuinely excited to work on or is it a task that feels more like a chore?
The variable introduced as data z is binary, 1 indicating I was excited to work on the task and 0 if it was a chore. 

I was initially expecting LOOCV to do much better than testing and training since we have a small data-set and LOOCV is usually recommended for smaller data-sets, but it not performing as well which can be justified by the high variability in our data and LOOCV being more prone to overfitting and bad with highly variable data.

## Section 6: Summary of the project, Results and conclusion
I defined the problem and my idea of what the solution would be
I started out by plotting the data I manually input. 
Then the next steps followed this order

* Using data as a whole:    
  - Linear Regression (80/20)
  - LOOCV
  - Regression Tree (80/20)
  - LOOCV

* Not happy, split the data
  - Linear Regression (80/20)
  - LOOCV
  - Regression Tree (80/20)
  - LOOCV
    
Each step was followed by a visualization and a RMSE and MSE. Here is a chart detailing them all.


Method|RMSE|MAE
---|:---:|---: 
Before splitting: Linear Regression (80/20 split)|1.8614445587797204| 3.0288461538461533
Before splitting: LOOCV on Linear Regression|4.465143637755054 |2.3672462021880403
Before splitting: Regression Tree (80/20 split)|0.7142857142857142|0.7142857142857142
Before splitting: LOOCV on Regression Tree|1.68|2.30
After splitting: Linear Regression (80/20 split)|1.0812689849711152|0.7808441558441576
After splitting: LOOCV on Linear Regression|3.9134020704410872|2.4110211329568534
After splitting: Regression Tree (80/20 split)|1.0812689849711152|0.7808441558441559
After splitting: LOOCV on Regression Tree|2.3367937540904204|2.227272727272727

A basic linear regression is not very impressive, just looking at the line of best fit tells us that this prediction is quite inaccurate and the mean squared error is also quite high. 
Since there is no "good" RMSE or MAE, we will compare the models among themselves at the end and see which one does the best job.

Surprisingly the results our RMSE and MAE are the lowest for the regression tree before we split our data into tasks that I am excited to work on and tasks that I am not excited to work on. I was hoping for the split to be more helpful but it was not. It is also important to note that I averaged the results after the split so in some instances the RMSE and MAE values might be lower for one of the splits and higher for the other.

Overall in order to get a model that I could use the predictions from, I have decided to wait until I have more data points, and then add them and run a regression tree on them. That will be the code that I will connect to my front end to for the predictions. 

A problem with our predictor model is that it gives us, bad results when we input 5 or more pomodoros since the training data on it, is just one data point. This is why it should be used with caution and shouldn't be used to estimate more than 5 pomodoros. Ideally, if you follow the rules of the pomodoro, a task that is estimated to take that long, is supposed to be broken up into two separate tasks to keep things manageable. 

I like to think that this predictor is almost like Thor's hammer (which only Thor could pick up) in the sense that it only works for people who respect the rule book of the pomodoro and don't bite off more than they can chew, and thus they are deserving of getting better time estimates for their valuable time.

