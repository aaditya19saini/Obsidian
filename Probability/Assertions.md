Assertion is an expression which will be TRUE unless there's a bug in the program. 
IF 
1. expression is TRUE:-> Does nothing
2. expression is False:-> an error message is displayed and the error message contains expressions that failed as the text and the number and the line of code. The program aborts using `std::abort`

Makes the debugging easier 
Example:
```
#include <cassert> // for assert()
#include <cmath> // for std::sqrt
#include <iostream>

double calculateTimeUntilObjectHitsGround(double initialHeight, double gravity)
{
  assert(gravity > 0.0); // The object won't reach the ground unless there is positive gravity.

  if (initialHeight <= 0.0)
  {
    // The object is already on the ground. Or buried.
    return 0.0;
  }

  return std::sqrt((2.0 * initialHeight) / gravity);
}

int main()
{
  std::cout << "Took " << calculateTimeUntilObjectHitsGround(100.0, -9.8) << " second(s)\n";

  return 0;
}```