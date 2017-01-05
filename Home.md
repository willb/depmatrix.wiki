# Basic notes for getting Maven dependency information

### Finding all profiles

`mvn help:all-profiles` will return a verbose list.  To get just the list of profiles, instead use `mvn help:all-profiles | grep Profile\ Id | cut -f2 -d: | cut -f1 -d\( | sort | uniq | tr -d ' ' | tr '\n' , `

