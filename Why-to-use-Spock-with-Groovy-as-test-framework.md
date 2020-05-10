Spock with Groovy, why should we use:

Spock is the newcomer in the test arena. The king of the arena is of course JUnit. Even though JUnit has served us well for the last 15 years, its age is starting to show. Spock comes with several fresh ideas that vastly improve unit testing.

## Test Structure

Sometimes when writing JUnit a test, we might notice there isn't an expressive way of breaking it up into parts. For example, if we were following behavior driven development, we might end up denoting the given when then parts using comments:

Spock addresses this problem with blocks. Blocks are a Spock native way of breaking up the phases of our test using labels. They give us labels for given when then and more:

**1. Setup (Aliased by Given)** – Here we perform any setup needed before a test is run. This is an implicit block, with code not in any block at all becoming part of it

**2. When** – This is where we provide a stimulus to what is under test. In other words, where we invoke our method under test

**3. Then** – This is where the assertions belong. In Spock, these are evaluated as plain boolean assertions, which will be covered later

**4. Expect** – This is a way of performing our stimulus and assertion within the same block. Depending on what we find more expressive, we may or may not choose to use this block

**5. Cleanup** – Here we tear down any test dependency resources which would otherwise be left behind. For example, we might want to remove any files from the file system or remove test data written to a database

@Test
def 'test definition goes here '() {

   given:

   int first = 2;
   int second = 4;
 
   when:

   int result = 2 + 2;
 
   then:

   assertTrue(result == 4)
}


Failure Context
Test Readability 
Data Tables

def "numbers to the power of two"(int a, int b, int c) {
  expect:
      Math.pow(a, b) == c
 
  where:
      a | b | c
      1 | 2 | 1
      2 | 2 | 4
      3 | 2 | 9
  }


Built-in Mocking
