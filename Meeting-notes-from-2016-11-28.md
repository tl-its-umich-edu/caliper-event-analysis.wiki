## Program flow, in general:
* One pass through the JSON data into data table: student id, timestamp, question id, topic, correct_answer, student_answer, submitted/quit
* Manipulate data with numpy or pandas (http://pandas.pydata.org/)
    * pandas handles date data better than numpy
    * pandas has aggregating features: 
    * d.groupby['id']['correct'].mean(), d.groupby['id']['correct'].sum()
    * d.groupby[‘q’].[‘time’].apply[lambda x: x<= 50] or d.groupby[‘q’].[‘time’].apply[function] where function is self-defined 

        For example, the `.groupby()` method.
        See: http://pandas.pydata.org/pandas-docs/stable/groupby.html
* matplotlib can be used for plotting graphs from the data 

## Problem Roulette Caliper event visualization ideas:

* We do not have full term PR data yet. It would be good to analyze the PR usage through out term
* Compare PR usage for specific course but offered by different instructors.
* For each topic within course, accumulative number of problems viewed (or attempted) by student; Is the pattern different between difficult question vs simple question? x-axis: time into the term; y-axis: accumulative questions answered/attempted
    This would serve as confirmation that students know how to use PR
* If we can get the data table having `(student_id, time, topic, question, response, is_response_correct, correct_answer)` we can plot/analyse students performance with questions in a topic. This will help understanding patterns among the students which questions take more/less time etc.

* When in term did student first use PR?
* During term, how much is each topic used?
* GPA (x) vs. utilization (y, num. of questions viewed or answered)

    Would require student data from some source (U-M central or instructor's data) to get GPA


