# As a consumer of the API
# I want to be able to call the API and pull back a people based on location

Inputs / Outputs

Inputs: locationId
Outputs: a list of people data objects (see json below)

Constraints / Filters / Rules

The API will:

* Provide the ability to specify a count of the number of people to be returned
* Default the sort of people returned by Publish Date
* Include logic to create the values for fields full name, listing, and short name


Acceptance Criteria

Scenario 1 (degenerate case): List all people where no people exist based on a specific location
Given 0 people exist
When listing all people filtered by specific location
Then 0 people are found

Scenario 2: List all people where one exists based on a specific location
Given 1 person exists
When listing all people filtered by specific locationId
Then 1 person is found