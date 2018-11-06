## Best guidelines for bug/question reporting!

### Isolate bug
The first step in writing a bug report is to identify exactly what the problem is. Saying "something is wrong" is not helpful; saying exactly what is wrong, and how to reproduce it, is. If you can tell exactly what is wrong, and reliably reproduce an example of the problem, you've isolated a bug. Please use GitHub markdowns while submitting bug. ref https://guides.github.com/features/mastering-markdown/

### Apply the following characteristics and techniques to report a bug -

* **Title**:
	The title should describe the problem as best as possible. Remember that the title is read more often than any other part of the bug report.

> Poor title: **error-message don't display correctly**

This title is not specific enough for someone to look at it a month from now, and remember what the bug report is referring to.

> Good title: **[CRUD:Offer Schema] error-message not displayed appropriated when invalid date format provided**

This title is an improvement over the previous title, because it is read more often than above.

Note: After submitting the issue, it is possible to improve the title.

### Description 
Full details of the issue, giving as much detail as possible. This can include:

* **Steps to Reproduce**: Steps to reproduce are the most important part of any bug report. If a developer is able to reproduce the bug, the bug is very likely to be fixed. If the steps are unclear, it might not even be possible to know whether the bug has been fixed.

> Example:
1. Go to <application url> with Internet Explorer version 10.0;
1. Make sure you are logged in;
1. Select Existing "My Preferences" menu;
1. Go to "Gender" and select male gender from box list;
1. Click "Save" button.


* **Actual Results**: What the application did after performing the above steps.
> Example: "There is no male gender in front of my user name."
* **Expected Results**: What the application should have done, if there was no bug.
> Example: "My gender is shown in front of my user name."

* **Environment Setup and Configuration**:
Please also include the environment setup and configuration information, such as OS, system build and platform etc. please specify in table format using markdowns

First Header 		| Second Header
--------------------| -------------------
Content from cell 1 | Content from cell 2

* **Test Data**: Please provide which test data has been used while reproducing the bug in markdowns format like requests, response and etc., but make sure that no confidential data is included or shown.

- Request/Response:
```
{
  "isIncluded": true,
  "count": 2,
  "inclusionParams": "{\"sku\":{\"isIncluded\":true,\"isWildCardSearch\":false,\"searchStr\":\"10000000000000-145556\"}}",
  "query" : "{\"$and\":[{\"sku\":{\"$in\":[\"10000000000000-145556\"]}}]}",
  "isDisabled" : false
}
```

* **Screenshots**: To attach a screenshot, please do drag and drop in text area, DO NOT attach by click the Upload File button. but make sure that no confidential data is included or shown.
![](https://user-images.githubusercontent.com/35221885/44704801-561a4000-aaba-11e8-9d8a-9958ae28ed65.png)

* **Labeling** : It is more **IMPORTANT** to labeling them with the labels as followed `Bug` or `Question`. Do NOT put Issues in GitHub without labeling them. Issue which asks whether something should be a bug, an enhancement, or nothing so it should be closed. So a question MUST change into one of these:​ 1) Bug​   2)Enhancement​  3)Closed Question Issue

* **Milestone**: Please add respective milestone to the bug if possible. if you're not clear please reach to leads. if not have then ignore this action. do NOT assume and add milestone if you're not clear and not know.

* **Assignee's/Subscribers**: You should ignore this field: If you know specific users who will be assignee in getting notified of this bug you can add them here.

* **Any additional Information**: 
Include any additional information such as URL(Test Rail/others), crash data, regression range etc.
> Example : 
	Test Case Suite: [TestRail](https://reactorcx.testrail.io/index.php?/runs/view/25)

### Avoid duplication - search first

You don't want to waste people's time reading issue reports that have already been covered by someone else. And in some areas, you may be penalized for writing such bug reports. So, search first, using the kinds of keywords that you would write into your report if needed.

If the problem has already been written into an issue report, it's sometimes useful to add additional facts if you have them.

### Suggestions
* Do NOT put Issues in Github which are not clear - it should either be a 1) `Bug`, 2) `Enhancement` or 3) `Question`. If it is a Question it has to be either resolved and closed, or turned into an Enhancement or Bug. 
* Do NOT put Issues in Girthub without labeling them with the labels Bug, Enhancement, or Question.
* You can NOT have an Issue that is in progress for more than 10 days. EVER. If it takes that long to do it, then something is wrong - either break it up into smaller issues, or clarify what you are trying to do.
* If an Issue is blocked due to Microsoft bugs, or whatever, move it back to the Backlog and check it later. You can mark it "on hold" in that case.
* Always test the latest available build.
* One bug per report.
* State useful facts, not opinions or complaints.
* If you can reproduce occasionally, but not after following specific steps, you must provide additional information for the bug to be useful.
* If you can't reproduce the problem, there's probably no use in reporting it, unless you provide unique information about its occurrence.
