# Agility Competition V1

This was the first of the agility competition labs in CSCI 160 at SMCC (February 2023). The lab was mostly about learning to read a UML class diagram and turn it into Java, and about the `Comparable` interface. The program reads 100 dogs from a competition file, sorts them by how fast they ran the course, prints the full list, and then prints a short "press release" about the winner.

The UML is in `AgilityContestV1.class.violet.html`. The driver, `Date` and `ElapsedTime` were given to us by Anne Applin. I wrote `Dog` and `Contest` from the diagram.

## Running it

```
javac -d out src/agilitycompetition/*.java
java -cp out agilitycompetition.AgilityCompetitionDriver competition.txt
```

The output is one line per dog, fastest first (birth date, breed, weight, name, owner, time, and age), and then the press release. This is the start and the end of a real run:

```
   0     10    1 2014 Irish Setter               49.00   Plato                Azalia 0 0 46 77  1.34
   1      4    1 2008 Toy Poodle                 10.00   Colette               Avram 0 0 49 2  7.37
   2      4    1 2013 Spaniel                    35.00   Eaton                Jorden 0 0 50 8  2.36
...
It was a beautiful day here at the park in South Portland where the 3rd annual city wide
agility competition
sponsored by Blue Bison
was held. Top honors go to Plato, a 49.00 lb 1 year old Irish Setter who ran the course in 46 seconds, and 77 milliseconds..
```

## My classes

`Dog` stores the birth date, breed, weight, name, owner and run time. It implements `Comparable`, and `compareTo()` compares the run times first. If two dogs have the same time, it compares their names so the order is always the same.

`Contest` has the location, sponsor and date of the competition and an `ArrayList` of dogs. `determineWinners()` sorts the list with `Collections.sort()`, which uses my `compareTo()`, and then takes the first dogs in the list as the winners.

## Problems I found later

When I ran it again in 2026, I noticed two things:

- In `determineWinners()` I wrote `second = ...` two times by mistake, so `third` is never set and `getThird()` returns `null`. The driver only prints the winner, so it doesn't show in the output.
- The birth dates in `competition.txt` are written day, month, year, but `Date` takes month, day, year. For 62 of the 100 dogs the "month" is bigger than 12, so `Date` resets it to 1, and the other 38 have the day and month switched. That's why Plato, born 24/10/2014, shows up as month 1, day 10, and why the ages are off.

In `AgilityV1LabWriteup.txt` I answered the lab questions about UML syntax and `compareTo()`. For the hardest part, I wrote that I struggled to understand UML syntax and the purpose of `compareTo()`, and with translating the UML into Java code. There was also a Version 2 of this lab later in the semester, which isn't on GitHub.
