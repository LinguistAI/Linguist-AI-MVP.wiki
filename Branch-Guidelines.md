# How to create and merge branches
1. Create your branch from the `dev` branch, as stated in our [getting started on a task Confluence guide](https://linguistai.atlassian.net/wiki/spaces/LINGUIST/pages/262158/How+to+get+started+working+on+a+task+using+GitHub).
2. When your work is done, merge back to the `dev` branch, as stated in our [finishing work on a task Confluence guide](https://linguistai.atlassian.net/wiki/spaces/LINGUIST/pages/425998/How+to+finish+working+on+a+task+using+GitHub).
3. After a few merges to the `dev` branch, open a PR to the `test` branch. The `test` branch is utilized for collectively testing the interactions of a variety of features before merging to the `main` branch.
4. When tests are successful, open a PR to the `main` branch from the `test` branch.

**`dev` branch:** _the branch which we work from_.

**`test` branch:** _the branch where we merge our changes and new features to test_.

**`main` branch:** _the branch which has the tested and working features_.