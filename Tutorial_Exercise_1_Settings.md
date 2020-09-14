# First exercise: settings
### cases/Tutorial/BasicTutorial/exercises/Tutorial_1_Settings.py

### explanation
The very first step for creating a case is to create a [world](https://github.com/GAP4HS3/code-one/wiki/Classes_World). The world "administrates" the case: all the other objects are attached to it and it is responsible for the progress of the run (activating the other objects, incrementing time, etc.). Creating a world requires a name.

Then, it is necessary to define three different settings:
* the relative path to the directory where all the information relative to a case are written.
* the seed for the random number generator. It can be a number or a string.
* the time settings are the start date, given in the format [datetime](https://docs.python.org/3.7/library/datetime.html); the length of a round, in hours, and the number of rounds simulated.


The typical lines to do this are the following:

    world = World("name_of_the_world")
    world.set_directory("path")
    world.set_random_seed("seed")
    world.set_time(start_date, length_of_a_round, length_of_the_simulation)


### task
This exercise requires you to write 4 lines:
* create a world named "tuto_world"
* the path: cases/Tutorial/BasicTutorial/Results/Settings
* set the random seed as "sunflower"
* set the start date at the 1st January of 2019, 00:00 AM, the time step at 1 hour and the duration of the simulation at 1 week (<=> 168 hours)

### [Presentation](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_0_Presentation)
### [Next exercise](https://github.com/GAP4HS3/code-one/wiki/Tutorial_Exercise_2_Natures)



