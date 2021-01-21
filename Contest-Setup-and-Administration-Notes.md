# Setup Tips

* When setting up each problem, be sure to set the **Number of Sample Cases** to at least 1. Otherwise, contestants will not be able
  to test their solution unless they pick the "Custom Input" option and provide their own input.

# During the Contest

## Dealing with incorrect judging data

If it's necessary to update the judge input/output files during the contest, just copy them directly to the appropriate subfolder of the db/problems folder. The system always uses whatever data is in those files when judging or rejudging contestant submissions.

Tip: To determine the correct subfolder of db/problems, navigate to Setup > Problems, click on the desired problem, and look in the URL of the browser for the problem ID. This ID is the folder of the problem in db/problems.

After updating judging data on disk, use the "Rejudge All" feature to rejudge all of the submissions for the problem in question. 