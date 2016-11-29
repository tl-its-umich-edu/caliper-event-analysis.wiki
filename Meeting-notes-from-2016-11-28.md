## Program flow, in general:
* Parse JSON into arrays
* Manipulate data with numpy or pandas (http://pandas.pydata.org/)
    * pandas handles date data better than numpy
    * pandas has aggregating features

        For example, the `.groupby()` method.
        See: http://pandas.pydata.org/pandas-docs/stable/groupby.html
* matplotlib can be used for plotting graphs from the data 

## Problem Roulette Caliper event visualization ideas:
* Topics within course, number of problems viewed (or attempted) by student

    This would serve as confirmation that students know how to use PR
* If we can get the data table having `(student_id, time, topic, question, response, is_response_correct, correct_answer)` we can plot/analyse students performance with questions in a topic. This will help understanding patterns among the students which questions take more/less time etc.

* When in term did student first use PR?
* During term, how much is each topic used?
* GPA (x) vs. utilization (y, num. of questions viewed or answered)

    Would require student data from some source (U-M central or instructor's data) to get GPA


