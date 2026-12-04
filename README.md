# Agility Competition V1

CSCI 160 lab at SMCC about turning a UML diagram into Java classes. The program reads 100 dogs from `competition.txt`, sorts them by their run time and prints a short press release about the winner.

I wrote `Dog`, which implements `Comparable` (run time first, then name), and `Contest`, which keeps the dogs in an `ArrayList` and sorts them with `Collections.sort()`. The driver, `Date`, `ElapsedTime` and the UML were given by Anne Applin.

```
javac -d out src/agilitycompetition/*.java
java -cp out agilitycompetition.AgilityCompetitionDriver competition.txt
```

End of the output:

```
was held. Top honors go to Plato, a 49.00 lb 1 year old Irish Setter who ran the course in 46 seconds, and 77 milliseconds..
```

Two problems I found later: `determineWinners()` sets `second` twice and never sets `third`, and the birth dates in the file are day/month/year while `Date` expects month/day/year, so the dates and ages are wrong.

My answers to the lab questions are in `AgilityV1LabWriteup.txt`.
