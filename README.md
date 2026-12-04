# Agility Competition V1

This is a lab I did for CSCI 160 at SMCC. The program reads 100 dogs from a dog agility competition, sorts them by how fast they ran the course, and prints a short press release about the winner.

The point of the lab was to learn how to read a UML diagram (`AgilityContestV1.class.violet.html`) and turn it into Java classes, and to use the `Comparable` interface.

## What I built

The driver (`AgilityCompetitionDriver`), `Date` and `ElapsedTime` were given to us. I wrote:

- `Dog`: holds the birth date, breed, weight, name, owner and run time. It implements `Comparable` so dogs are compared by run time first, and by name if two times are the same.
- `Contest`: holds the location, sponsor, date and an `ArrayList` of dogs. `determineWinners()` sorts the list with `Collections.sort()` and picks the top dogs.

## How to run it

Open it in NetBeans with `competition.txt` as the run argument, or:

```text
javac -d out src/agilitycompetition/*.java
java -cp out agilitycompetition.AgilityCompetitionDriver competition.txt
```

## Example output

The program prints all 100 dogs from fastest to slowest (birth date, breed, weight, name, owner, time, age), then the press release. This is the start and the end of the real output:

```text
   0     10    1 2014 Irish Setter               49.00   Plato                Azalia 0 0 46 77  1.34
   1      4    1 2008 Toy Poodle                 10.00   Colette               Avram 0 0 49 2  7.37
   2      4    1 2013 Spaniel                    35.00   Eaton                Jorden 0 0 50 8  2.36
...
It was a beautiful day here at the park in South Portland where the 3rd annual city wide
agility competition
sponsored by Blue Bison
was held. Top honors go to Plato, a 49.00 lb 1 year old Irish Setter who ran the course in 46 seconds, and 77 milliseconds..
```

## Problems I found later

- In `determineWinners()` I set `second` two times by mistake and never set `third`, so `getThird()` always returns `null`. It doesn't show in the output because the driver only uses the winner, but it's a bug.
- The birth dates in `competition.txt` are day, month, year, but the `Date` constructor takes month, day, year. So for 62 of the 100 dogs the "month" is bigger than 12, gets reset to 1, and the dates and ages in the output are off. The other 38 have the day and month swapped. For example Plato was born 24/10/2014 but shows up as month 1, day 10.

## What I learned

- How to read a UML diagram: the class name, the attributes and the methods, and what `+`, `-` and `#` mean
- How `compareTo()` works and how it lets `Collections.sort()` sort my own objects
- Breaking a program into classes that each have one job

To be honest, the hardest part for me was going from the UML to actual Java code. I wrote about that in `AgilityV1LabWriteup.txt`.

## Credits

- Starter code (`AgilityCompetitionDriver`, `Date`, `ElapsedTime`), the UML and the data file: Anne Applin, CSCI 160 at SMCC
- `Dog` and `Contest`: me, Joel Kalala
