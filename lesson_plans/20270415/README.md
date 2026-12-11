# Lesson plan

- When: 2027-04-15 9:00-12:00 and around 15:00-16:00 
- Author: Richel

## 2026-12-07

Me and the course leaders met and agreed on a teaching goal:

- I have locally worked with my code/documentation/data
  on a version controlled system
- (optional, i.e. for advanced/lucky learners) ... 
  with a standard branching workflow

I have made it clear that I think using a local program (e.g. GitHub Desktop)
is a bad idea and that I will use it in my teaching this time.
I expect learners to fail (or being unable to) install such a program. 

First sketch of subgoals:

<!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

Session|Goal
-------|---------------------------------------------------------------------------------------
1      |I have uploaded and put a version on my code/documentation/data using the web interface
2      |I have uploaded and put a version on my code/documentation/data using a local program
3      |I have developed a next release on a `develop` branch using the web interface
.      |I have developed a next release on a `develop` branch using a local program

<!-- markdownlint-enable MD013 -->

I think this is enough content for an advanced learner.

I remember the spread in skills when I attended the course, so I need
to be learner-centered and have an IRL mechanism to pace myself.

This would make the schedule something like:

Time |Session
-----|--------------
09:00|Not me: Feedback Day 2
09:10|Session 1
10:10|Coffee
10:30|Session 2
11:15|Break
11:30|Session 3
11:50|Invite anonymous feedback
12:00|Lunch
13:00|Not me: something
15:00|Assist

Next step: discuss with TA and previous teacher.

## 14:04

Ah, I have already been committing to the wrong branch.
I assumed the main branch is the `main` branch.
Instead, it is `gh-pages`.

Yes, I should definitely read the manual,
as there are also Forks being used.

![branches and forks](20261207_branches.png)

## 2026-12-10

Talked with the TA and she is fine with the learning outcomes.
She will make sure all learners have the tool of choice, GitHub
Desktop installed. I am happy about that. I do wonder how learners that
do not have admin rights are being taken care of. Let's see, maybe this
problem does not occur with these learners ...?

I still fail to understand why using a tool (in this case, GitHub Desktop)
is so important. As I am in the minority here, I assume I am to blame.
I feel that a course called 'Introduction to Data Management'
is about managing data, where tools are only used when relevant.
I remember the OpenRefine tool session, which I do think is a relevant
tool to clean up data in a reproducible way when assuming beginners.
For version control, however, the GitHub web interface provides all the
options that beginners need, so why add a tool? It feels like another
attack surface for things to go wrong. Let's try this out and do the
following:

- During teaching, estimate how much of the questions were about the tool.
  This should not be a substantial amount; most questions should be
  about version control (great!), a substantial amount about
  GitHub (unavoidable, it is the first workings with version control),
  and only little about the tool
- At the evaluation, ask: 'Learning GitHub Desktop next to the GitHub web
  interface was worth my time yes/no'

For the repo, I will untangle this one day:

- Use `main` for timeless thins
- Put my lesson plan, evaluation and reflection on main
- Create 'release branch' when needed
- ?automatically push to `gh-pages` using a CI script

I do need to look up how to pace student-centered learning in the
classroom. I remember that at the course, there were post-its that
could be used.

I do need to look up how to group learners into singletons
and people that want to work together. I think this is best done
at the moment the learners come in: putting them at the pre-set tables.

I do need to look up how to do cold calling in a classroom:
how can people indicate that they do not want to? I remember that at the
course, there were post-its that could be used, but this feels too
artificial; I want something more subtle. Or maybe I pretend to
ignore people that may have social, by cold calling pseudo-randomly (i.e.
only people that seem not too shy).

I decided to give 10 minutes to the anonymous feedback, as I want the
learners to have the time. I also should walk out of the room,
to help them be truthful. I need to discuss this with the TA too.

## Todo

- Find in-classroom mechanism to pace learners
- Find in-classroom mechanism to group learners into singletons or duos
- Find in-classroom mechanism for cold calling: do pseudo-randomly?
- Find in-classroom mechanism for anonymous evaluation

### Create evaluation

- I have uploaded and put a version on my code/documentation/data using the web interface yes/no
- I have uploaded and put a version on my code/documentation/data using a local program yes/no
- I have developed a next release on a `develop` branch using the web interface yes/no
- I have developed a next release on a `develop` branch using a local program yes/no
- Learning GitHub Desktop next to the GitHub web interface was worth my time yes/no
- Any other feedback?

Evaluation results I will be happy with:

- Richel went too slow: the course is aimed at beginners

Evaluation results I will ignore:

- Richel should lecture: I care about the learners actually
  learning something

Evaluation results I will be unhappy with:

- Richel went too fast: this means I did not do student-centered teaching
