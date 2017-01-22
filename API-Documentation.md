The full API documentation is automatically generated from the code, and thus
is always up to date with the code in `master`.

To use *any* of the C++ classes or C functions, just `#include "present.h"`.

Even though each type and its corresponding functions are defined in a separate
header file, it is recommended (and required if you are using C++) to just
include `present.h`, which includes all the others.

| C++ Class    | C Functions     |
|--------------|-----------------|
| [ClockTime]  | [clock-time.h]  |
| [Date]       | [date.h]        |
| [DayDelta]   | [day-delta.h]   |
| [MonthDelta] | [month-delta.h] |
| [TimeDelta]  | [time-delta.h]  |
| [Timestamp]  | [timestamp.h]   |

================================================================================
`present.h` also defines a shortcut macro called `present_delta` that can be
used to more easily create instances of the 3 delta types (DayDelta, MonthDelta,
and TimeDelta). For more, see [present.h].

[ClockTime]:  https://jhartz.github.io/present/doc/html/structClockTime.html
[Date]:       https://jhartz.github.io/present/doc/html/structDate.html
[DayDelta]:   https://jhartz.github.io/present/doc/html/structDayDelta.html
[MonthDelta]: https://jhartz.github.io/present/doc/html/structMonthDelta.html
[TimeDelta]:  https://jhartz.github.io/present/doc/html/structTimeDelta.html
[Timestamp]:  https://jhartz.github.io/present/doc/html/structTimestamp.html

[clock-time.h]:  https://jhartz.github.io/present/doc/html/clock-time_8h.html
[date.h]:        https://jhartz.github.io/present/doc/html/date_8h.html
[day-delta.h]:   https://jhartz.github.io/present/doc/html/day-delta_8h.html
[month-delta.h]: https://jhartz.github.io/present/doc/html/month-delta_8h.html
[time-delta.h]:  https://jhartz.github.io/present/doc/html/time-delta_8h.html
[timestamp.h]:   https://jhartz.github.io/present/doc/html/timestamp_8h.html

[present.h]: https://jhartz.github.io/present/doc/html/present_8h.html