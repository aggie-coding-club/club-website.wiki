ACC projects are the core reason for the existence of this club, so it only makes sense that we handle aspects of managing the workflow for proposing and approving a project, as well as simplify the amount of work involved in placing interested members on projects.

The ACC project placement workflow used to go like this:
1. Project applications would open, and members would indicate via Google Form their project preferences, in order of first-choice, second-choice, and third-choice.
2. A few officers would spend an extended period of time manually determining who to place on what project. This usually meant that members who applied to be on a project generally didn't hear back until about a month or two later, which is a significant chunk of time during the semester.
3. Officers would then go through the newly-assigned teams and manually add the new members to each channel on Slack, where project managers could then begin work on the project.

The main bottleneck in this process lay in step 2, so I set about looking for a better solution.  Ultimately, I settled on using a modification of the [Hungarian algorithm](https://en.wikipedia.org/wiki/Hungarian_algorithm) to assign members to projects.

# Modified Hungarian Algorithm
Before continuing, make sure you at least read the [basic walkthrough](https://en.wikipedia.org/wiki/Hungarian_algorithm#Matrix_interpretation) of the Hungarian algorithm found on Wikipedia.

Basically, the problem of assigning people to projects can be generalized to the problem of assigning people to tasks. Assigning a member to a spot on a team incurs some kind of "cost", as we lose a spot for another member to be assigned.  The goal of the Hungarian algorithm is to assign every person to a "task" so that the total cost of allocating people to "tasks" is minimized.

## Formalization
In this section, I'll basically demonstrate the relationship between the problem we faced and how we can represent it in the algorithm. The traditional way to represent the problem is through a matrix, so that's what I'll be using. People are the rows, and "tasks" are the columns.

### People
This is a simple enough equivalency: The Hungarian algorithm is designed for assigning _people_ to tasks. In this case, we're representing people based on their `ProjectApplication`. Check out the [projects models](projects-models) page for more information on the `ProjectApplication` model, but the key pieces of information about the `ProjectApplication` model is that a member can only have ___ONE___ `ProjectApplication` at a time, that the model references the user who created it, and also has the referenced user's rankings of their top three projects.

### "Tasks"
This equivalency takes a little bit of time to understand. In the original algorithm, tasks are just that: tasks that one person can complete. So how does that translate to teams, which are made up of multiple people?

<table>
  <tr>
    <th></th>
    <th>Team A</th>
    <th>Team B</th>
    <th>Team C</th>
    <th>Team D</th>
  </tr>
  <tr>
    <td>Application 1</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Application 2</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Application 3</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

This equivalency doesn't really hold, since multiple members can be assigned to the same team. So how could we better represent this?

**What if we instead represented teams as membership slots?**
<table>
  <tr>
    <th></th>
    <th colspan="3">Team A</th>
    <th colspan="3">Team B</th>
    <th colspan="2">Team C</th>
    <th>Team D</th>
  </tr>
  <tr>
    <td></td>
    <td>Team A Member 1</td>
    <td>Team A Member 2</td>
    <td>Team A Member 3</td>
    <td>Team B Member 1</td>
    <td>Team B Member 2</td>
    <td>Team B Member 3</td>
    <td>Team C Member 1</td>
    <td>Team C Member 2</td>
    <td>Team D Member 1</td>
  </tr>
  <tr>
    <td>Application 1</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Application 2</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Application 3</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

This equivalency makes more sense! Now there's a 1:1 correspondence between `ProjectApplication`s and member slots, so the Hungarian algorithm will work!

Let's fill out this matrix a little bit.

## Costs
The Hungarian algorithm takes a _cost matrix_, which is supposed to represent the "cost" of assigning a person to a task. In this case, the "cost" of assigning a person to a member slot is already built into our `ProjectApplication` model! 

It's a member's preferences!

Look at it like this: say `Application 1` lists their project preferences in this order:
1. Team 1
2. Team 2
3. Team 3

The cost of assigning the person associated with `Application 1` is actually the number associated with their preference. In other words,

| Preference | Team  | Cost |
|------------|-------|------|
|First       | Team A|1     |
|Second      | Team B|2     |
|Third       | Team C|3     |

Remember, the Hungarian algorithm aims to ***minimize*** cost, so the lower a cost, the better it is.

## Building the Cost Matrix
Now, let's assume that our `ProjectApplications` look something like...

**`ProjectApplication 1`**

| Preference | Team  | Cost |
|------------|-------|------|
|First       | Team A|1     |
|Second      | Team B|2     |
|Third       | Team C|3     |

***

**`ProjectApplication 2`**

| Preference | Team  | Cost |
|------------|-------|------|
|First       | Team A|1     |
|Second      | Team C|2     |
|Third       | Team D|3     |

***

**`ProjectApplication 3`**

| Preference | Team  | Cost |
|------------|-------|------|
|First       | Team B|1     |
|Second      | Team A|2     |
|Third       | Team C|3     |

Cool! Let's fill out the matrix.

<table>
  <tr>
    <th></th>
    <th colspan="3">Team A</th>
    <th colspan="3">Team B</th>
    <th colspan="2">Team C</th>
    <th>Team D</th>
  </tr>
  <tr>
    <td></td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 3</td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 3</td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 1</td>
  </tr>
  <tr>
    <td>Application 1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>3</td>
    <td>3</td>
    <td></td>
  </tr>
  <tr>
    <td>Application 2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td></td>
    <td></td>
    <td></td>
    <td>2</td>
    <td>2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>Application 3</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>3</td>
    <td>3</td>
    <td></td>
  </tr>
</table>

But what about those missing cells? What do we put into those? We _really_ don't want to assign somebody to a project that they didn't write in their preferences. That would be really bad. So let's associate that with a really high cost. Something like... 999.

<table>
  <tr>
    <th></th>
    <th colspan="3">Team A</th>
    <th colspan="3">Team B</th>
    <th colspan="2">Team C</th>
    <th>Team D</th>
  </tr>
  <tr>
    <td></td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 3</td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 3</td>
    <td>Member 1</td>
    <td>Member 2</td>
    <td>Member 1</td>
  </tr>
  <tr>
    <td>Application 1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>3</td>
    <td>3</td>
    <td>999</td>
  </tr>
  <tr>
    <td>Application 2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>999</td>
    <td>999</td>
    <td>999</td>
    <td>2</td>
    <td>2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>Application 3</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>3</td>
    <td>3</td>
    <td>999</td>
  </tr>
</table>

Cool! Now we've got a fully-fledged cost matrix, which we can then pass through the Hungarian algorithm!

**What's wrong with this algorithm?**