# Guidelines for contributors:

* Each code submission should include an issue identifier number to reference what is being addressed by this change.
* Each code submission that includes new code branches must include automated test cases to exercise the new code branches added.
* Commits should be signed and DCO approved. More information on how to setup your GPG keys: https://docs.releng.linuxfoundation.org/en/latest/gpg.html 

# Guidelines for committers/PTL:

* When performing code reviews, committers should check the following items:
  * Make sure CI versification was successful.
  * Verify that the submission contains appropriate test cases.
  * Verify that the commit message is explicit and is appropriate for the code being changed/added/removed.
* After code is merged, the committer should make sure any post CI processing was successful.

# Branch guidelines:
