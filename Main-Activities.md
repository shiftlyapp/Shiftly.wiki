### General
The application has various activities. Here are the most important activities that every programmer should be familiar with:

1. `LoginActivity` and `SignupActivity`

2. `GroupListsActivity`

3. `GroupCreationActivity`

4. `OptionsListActivity`

5. `ScheduleViewActivity`

### The Activities

1. **`LoginActivity`** and **`SignupActivity`** - these activities are responsible for the login and signup actions in the application. Each of these activities is synchronised with the firebase database in order to validate a user's sign in (LoginActivity) and register a new user (SignupActivity).
Note that another feature is "Forgot password" in the LoginActivity, which prompts the user to enter an email address and then reset the user's password via this address.

Following is code from the `LoginActivity` that shows the handling of the validation of a user when a user signs in.

```java
findViewById(R.id.login_button).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (mAwesomeValidation.validate()) {
                    String password = password_edt.getText().toString();
                    String email = email_edt.getText().toString();
                    mAuth.signInWithEmailAndPassword(email, password)
                            .addOnCompleteListener(LoginActivity.this, new OnCompleteListener<AuthResult>() {
                                @Override
                                public void onComplete(@NonNull Task<AuthResult> task) {
                                    if (task.isSuccessful()) {
                                        currentUser = mAuth.getCurrentUser();
                                        finish();
                                        startActivity(new Intent(getApplicationContext(),
                                                GroupListsActivity.class));
                                    } else {
                                        // If sign in fails, display a message to the user.
                                        try {
                                            throw task.getException();
                                        } catch (FirebaseAuthInvalidUserException e) {
                                            sbError = getResources().getString(R.string.err_invalid_email);
                                            email_edt.requestFocus();
                                        } catch (FirebaseAuthInvalidCredentialsException e) {
                                            sbError = getResources().getString(R.string.err_invalid_pass);
                                            password_edt.requestFocus();
                                        } catch (FirebaseTooManyRequestsException e) {
                                            sbError = getResources().getString(R.string.err_login_attempts);
                                        } catch (Exception e) {
                                            sbError = task.getException().getMessage();
                                        }
                                        showCustomSnackBar(sbError);
                                    }
                                }
                            });
                }
            }
        });
```

2. **`GroupListsActivity`** - this activity is responsible for displaying the two fragments of the group lists - one for the groups that the user manages, meaning all of the groups that the user is their admin, and one for the groups that the user belongs to, meaning all of the groups that the user has joined as non-admin. Each of the lists is a list of type `RecyclerView`.


3. **`GroupCreationActivity`** - this is the first of three activities that are responsible for creating a new group by a user. This activity lets the user set a name for the group and upload a picture for the group. After that, the `TimeslotsConfigActivity` is being called (more on this in section 4 in this page). After the admin has set the time slots for the shifts, the last for the group creation process is the GroupCreationActivityConfirm activity. This activity creates the group, and presents the group code, which is the group's UUID, for the admin to share with the employees.

4. **`OptionsListActivity`** - this is the activity that is responsible for selecting each employee's options by each employee. This activity consists of a `RecyclerList` and an `RecyclerViewAdapter` that is defined in the `OptionsListAdapter` class.

Following is code from the activity. It shows the two main methods which are `onGroupClick` and `onChildClick`. `onGroupClick` handles everything that has to do when the user clicks on a day in the expandable list - each day is one group. `onChildClick` handles everything that has to do when the user clicks on a specific time slot - each time slot is one child. In the case of on group click, the day should expand/collapse accordingly. In the case of on child click the checkbox should change its state and the state should be updated.

```java
        expandableListView.setOnGroupClickListener(new ExpandableListView.OnGroupClickListener() {
            @Override
            public boolean onGroupClick(ExpandableListView parent, View v, int groupPosition, long id) {
                    if (parent.isGroupExpanded(groupPosition)) {
                        parent.collapseGroup(groupPosition);
                    } else {
                        parent.expandGroup(groupPosition);
                    }
                    return true;
            }
        });

        expandableListView.setOnChildClickListener(new ExpandableListView.OnChildClickListener() {

            @Override
            public boolean onChildClick(ExpandableListView parent, View v, int groupPosition, int childPosition, long id) {
                CheckBox child = v.findViewById(R.id.expandable_child_items);
                boolean child_is_checked = child.isChecked();

                if (child_is_checked) {
                    checked_items.get(groupPosition).put(getShiftDayAndLetter(groupPosition,childPosition), true);
                } else {
                    checked_items.get(groupPosition).put(getShiftDayAndLetter(groupPosition,childPosition), false);
                }
                return false;
            }
        });
```

5. **`ScheduleViewActivity`** - this is the activity that is responsible for displaying the different views of the schedule. It contains 3 different fragments - one for Daily view, one for Weekly view and one for the Agenda. This activity uses an external library.