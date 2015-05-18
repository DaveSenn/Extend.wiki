# DateTimeEx
 Class containing some extension methods for [System.DateTime](System.DateTime).

*  [Age(DateTime,Nullable{DateTime})](#1526076980)
*  [Elapsed(DateTime)](#345284717)
*  [EndOfDay(DateTime)](#-1072886718)
*  [EndOfMonth(DateTime)](#-991486791)
*  [EndOfWeek(DateTime,DayOfWeek)](#784753781)
*  [EndOfYear(DateTime)](#-1330748958)
*  [FirstDayOfWeek(DateTime)](#-582223806)
*  [Intersects(DateTime,DateTime,DateTime,DateTime)](#-149476942)
*  [IsAfternoon(DateTime)](#-2105125842)
*  [IsDateEqual(DateTime,DateTime)](#366013399)
*  [IsFuture(DateTime)](#-1229306941)
*  [IsMorning(DateTime)](#457383544)
*  [IsPast(DateTime)](#1977466580)
*  [IsSameDay(DateTime,DateTime)](#-1258795110)
*  [IsSameMonthAndYear(DateTime,DateTime)](#-504852015)
*  [IsTimeEquals(DateTime,DateTime)](#-570162205)
*  [IsToday(DateTime)](#735526417)
*  [IsWeekdDay(DateTime)](#1253848539)
*  [IsWeekendDay(DateTime)](#394274090)
*  [LastDayOfWeek(DateTime)](#2031380788)
*  [NextMonthStart(DateTime)](#-813579451)
*  [NextWeekDay(DateTime)](#-1074224595)
*  [StartOfDay(DateTime)](#460292744)
*  [StartOfMonth(DateTime)](#-1198516892)
*  [StartOfWeek(DateTime,DayOfWeek)](#-1255094148)
*  [StartOfYear(DateTime)](#810010657)
*  [ToFullDateTimeString(DateTime)](#736560358)
*  [ToFullDateTimeString(DateTime,Globalization.CultureInfo)](#-770865487)
*  [ToFullDateTimeString(DateTime,Globalization.DateTimeFormatInfo)](#2130033770)
*  [ToLongDateShortTimeString(DateTime)](#1228273562)
*  [ToLongDateShortTimeString(DateTime,Globalization.CultureInfo)](#-1274581999)
*  [ToLongDateShortTimeString(DateTime,Globalization.DateTimeFormatInfo)](#-1145485000)
*  [ToLongDateString(DateTime)](#-963507333)
*  [ToLongDateString(DateTime,Globalization.CultureInfo)](#2111486969)
*  [ToLongDateString(DateTime,Globalization.DateTimeFormatInfo)](#1454746877)
*  [ToLongTimeString(DateTime)](#-549315712)
*  [ToLongTimeString(DateTime,Globalization.CultureInfo)](#433329437)
*  [ToLongTimeString(DateTime,Globalization.DateTimeFormatInfo)](#1679202463)
*  [ToMonthDayString(DateTime)](#-1299616649)
*  [ToMonthDayString(DateTime,Globalization.CultureInfo)](#-873442744)
*  [ToMonthDayString(DateTime,Globalization.DateTimeFormatInfo)](#908813585)
*  [ToMonthString(DateTime)](#71563412)
*  [ToMonthString(DateTime,Globalization.CultureInfo)](#-1900242736)
*  [ToMonthString(DateTime,Globalization.DateTimeFormatInfo)](#739283718)
*  [Tomorrow(DateTime)](#1413134623)
*  [ToShortDateLongTimeString(DateTime)](#-814053611)
*  [ToShortDateLongTimeString(DateTime,Globalization.CultureInfo)](#-1827352686)
*  [ToShortDateLongTimeString(DateTime,Globalization.DateTimeFormatInfo)](#2007522002)
*  [ToShortDateString(DateTime)](#-469332204)
*  [ToShortDateString(DateTime,Globalization.CultureInfo)](#1227333447)
*  [ToShortDateString(DateTime,Globalization.DateTimeFormatInfo)](#-1888077109)
*  [ToShortDateTimeString(DateTime)](#1860549363)
*  [ToShortDateTimeString(DateTime,Globalization.CultureInfo)](#-1320690017)
*  [ToShortDateTimeString(DateTime,Globalization.DateTimeFormatInfo)](#-2078052542)
*  [ToShortTimeString(DateTime)](#-1245882962)
*  [ToShortTimeString(DateTime,Globalization.CultureInfo)](#8190820)
*  [ToShortTimeString(DateTime,Globalization.DateTimeFormatInfo)](#1270015690)
*  [ToSortableDateTimeString(DateTime)](#1983512977)
*  [ToSortableDateTimeString(DateTime,Globalization.CultureInfo)](#269436069)
*  [ToSortableDateTimeString(DateTime,Globalization.DateTimeFormatInfo)](#-227889078)
*  [ToUniversalSortableDateTimeString(DateTime)](#-1656459975)
*  [ToUniversalSortableDateTimeString(DateTime,Globalization.CultureInfo)](#-1401725310)
*  [ToUniversalSortableDateTimeString(DateTime,Globalization.DateTimeFormatInfo)](#1118926787)
*  [ToUniversalSortableLongDateTimeString(DateTime)](#-1558411630)
*  [ToUniversalSortableLongDateTimeString(DateTime,Globalization.CultureInfo)](#540695439)
*  [ToUniversalSortableLongDateTimeString(DateTime,Globalization.DateTimeFormatInfo)](#786056069)
*  [ToYearMonthString(DateTime)](#1447831289)
*  [ToYearMonthString(DateTime,Globalization.CultureInfo)](#-829134909)
*  [ToYearMonthString(DateTime,Globalization.DateTimeFormatInfo)](#-1394015467)
*  [Yesterday(DateTime)](#-229420207)

# Methods

### Age(DateTime,Nullable{DateTime})
<a name="1526076980" />

 Calculates the difference between the year of the current and the given date time.

> **Remarks** **now** can be smaller than **dateTime** , which results in negative results. Source from: http://stackoverflow.com/questions/9/how-do-i-calculate-someones-age-in-c 

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time value. |
| now | Nullable{DateTime} |  The 'current' date used to calculate the age, or null tu use [System.DateTime.Now](System.DateTime.Now). |
 The difference between the year of the current and the given date time.

### Elapsed(DateTime)
<a name="345284717" />

 Calculates the elapsed time between the given date time value and DateTime.Now.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time value. |
 Returns the elapsed time between the given date time value and DateTime.Now.

### EndOfDay(DateTime)
<a name="-1072886718" />

 Returns the last moment of the day ("23:59:59:999") represented by the given date time value.

|Name|Type|Description|
|:---|:---|:----------|
| day | DateTime |  The day to get the end of. |
 Returns the last moment of the day ("23:59:59:999") represented by the given date time value.

### EndOfMonth(DateTime)
<a name="-991486791" />

 Returns the last moment ("23:59:59:999") of the month represented by the given date time value.

|Name|Type|Description|
|:---|:---|:----------|
| month | DateTime |  The @this to act on. |
 Returns the last moment ("23:59:59:999") of the month represented by the given date time value.

### EndOfWeek(DateTime,DayOfWeek)
<a name="784753781" />

 Returns the last day of the current week.
                Note: This method uses the given day as last day of the week.
                Default is Sunday.

|Name|Type|Description|
|:---|:---|:----------|
| week | DateTime |  The week to return the end of. |
| lastDayOfWeek | DayOfWeek |  The last day of the week. Default is Sunday. |
 Returns the last day of the current week.

### EndOfYear(DateTime)
<a name="-1330748958" />

 Returns the last moment ("23:59:59:999") of the year represented by the given date time.

|Name|Type|Description|
|:---|:---|:----------|
| year | DateTime |  The year to return the end of. |
 Returns the last moment ("23:59:59:999") of the year represented by the given date time.

### FirstDayOfWeek(DateTime)
<a name="-582223806" />

 Returns the first day of the week, represented by the given date time.

|Name|Type|Description|
|:---|:---|:----------|
| week | DateTime |  The week to return the first day of. |
 Returns the first day of the week, represented by the given date time.

### Intersects(DateTime,DateTime,DateTime,DateTime)
<a name="-149476942" />

 Checks if the two date ranges intersects.

|Name|Type|Description|
|:---|:---|:----------|
| startDate | DateTime |  The start date. |
| endDate | DateTime |  The end date. |
| intersectingStartDate | DateTime |  The intersecting start date. |
| intersectingEndDate | DateTime |  The intersecting end date. |
 Returns true if the two date ranges intersects, otherwise false.

### IsAfternoon(DateTime)
<a name="-2105125842" />

 Checks whether the given date time value is at afternoon or not.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to check. |
 Returns true if the date time value is at afternoon, otherwise false.

### IsDateEqual(DateTime,DateTime)
<a name="366013399" />

 Checks if the date is equals to the given date.

|Name|Type|Description|
|:---|:---|:----------|
| date | DateTime |  The date. |
| dateToCompare | DateTime |  Date to compare. |
 Returns true if the date is equals to the given date, otherwise false.

### IsFuture(DateTime)
<a name="-1229306941" />

 Checks if the date time value is in the future.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The @date time to check. |
 Returns true if the value is in the future, otherwise false.

### IsMorning(DateTime)
<a name="457383544" />

 Checks is the date time value is morning.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to check. |
 Returns true if the date time is morning, otherwise false.

### IsPast(DateTime)
<a name="1977466580" />

 Checks if the date time value is in the past.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to check. |
 Returns true if the value is in the past, otherwise false.

### IsSameDay(DateTime,DateTime)
<a name="-1258795110" />

 Gets whether the given date-time values are the same day.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The first date-time value. |
| otherDateTime | DateTime |  The second date-time value. |
 Returns true if the given date-time values are the same day, otherwise false.

### IsSameMonthAndYear(DateTime,DateTime)
<a name="-504852015" />

 Gets whether the given date-time values are the same month and year.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The first date-time value. |
| otherDateTime | DateTime |  The second date-time value. |
 Returns true if the given date-time values are the same month and year, otherwise false.

### IsTimeEquals(DateTime,DateTime)
<a name="-570162205" />

 Checks if the time is equals to the given time.

|Name|Type|Description|
|:---|:---|:----------|
| time | DateTime |  The time to check. |
| timeToCompare | DateTime |  The time to compare. |
 Returns true if the time is equals, otherwise false.

### IsToday(DateTime)
<a name="735526417" />

 Checks if the given date time is today.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to check. |
 Returns true if the date time value is today, otherwise false.

### IsWeekdDay(DateTime)
<a name="1253848539" />

 Checks if the given day is a week day (MOnday - Friday).

|Name|Type|Description|
|:---|:---|:----------|
| day | DateTime |  The day to check. |
 Returns true if the day is a week day, otherwise false.

### IsWeekendDay(DateTime)
<a name="394274090" />

 Checks if the given day is a weekend day (Saturday or Sunday).

|Name|Type|Description|
|:---|:---|:----------|
| day | DateTime |  The day to check. |
 Returns true if the day is a weekend day, otherwise false.

### LastDayOfWeek(DateTime)
<a name="2031380788" />

 Returns the last day of the given week.

|Name|Type|Description|
|:---|:---|:----------|
| week | DateTime |  The week to get the last day of. |
 Returns the last day of the given week.

### NextMonthStart(DateTime)
<a name="-813579451" />

 Returns the first day of the next month, based on the given date-time value.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date-time value. |
 Returns the first day of the next month, based on the given date-time value.

### NextWeekDay(DateTime)
<a name="-1074224595" />

 Gets the next week day, based on the given day.

|Name|Type|Description|
|:---|:---|:----------|
| day | DateTime |  The day. |
 Returns the next week day (can be **day** if the given day is a week day).

### StartOfDay(DateTime)
<a name="460292744" />

 Returns the start of the given day ("00:00:00:000").

|Name|Type|Description|
|:---|:---|:----------|
| day | DateTime |  The day to get the start of. |
 Returns the start of the given day ("00:00:00:000").

### StartOfMonth(DateTime)
<a name="-1198516892" />

 Returns the start of the given month (with time set to "00:00:00:000").

|Name|Type|Description|
|:---|:---|:----------|
| month | DateTime |  The month to get the start of. |
 Returns the start of the given month (with time set to "00:00:00:000").

### StartOfWeek(DateTime,DayOfWeek)
<a name="-1255094148" />

 Returns the first day of the current week.
                Note: This method uses the given day as first day of the week.
                Default is Monday.

|Name|Type|Description|
|:---|:---|:----------|
| week | DateTime |  The week to return the start of. |
| firstDayOfWeek | DayOfWeek |  The first day of the week. Default is Monday. |
 Returns the first day of the current week.

### StartOfYear(DateTime)
<a name="810010657" />

 Returns the start of the given year with time set to "00:00:00:000".

|Name|Type|Description|
|:---|:---|:----------|
| year | DateTime |  The year to get the start of. |
 Returns the start of the given year with time set to "00:00:00:000".

### ToFullDateTimeString(DateTime)
<a name="736560358" />

 Converts the DateTime value to a full date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a full date time string.

### ToFullDateTimeString(DateTime,Globalization.CultureInfo)
<a name="-770865487" />

 Converts the DateTime value to a full date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a full date time string.

### ToFullDateTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="2130033770" />

 Converts the DateTime value to a full date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a full date time string.

### ToLongDateShortTimeString(DateTime)
<a name="1228273562" />

 Converts the DateTime value to a long date short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a long date short time string.

### ToLongDateShortTimeString(DateTime,Globalization.CultureInfo)
<a name="-1274581999" />

 Converts the DateTime value to a long date short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a long date short time string.

### ToLongDateShortTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="-1145485000" />

 Converts the DateTime value to a long date short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a long date short time string.

### ToLongDateString(DateTime)
<a name="-963507333" />

 Converts the DateTime value to a long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a long date time string.

### ToLongDateString(DateTime,Globalization.CultureInfo)
<a name="2111486969" />

 Converts the DateTime value to a long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a long date time string.

### ToLongDateString(DateTime,Globalization.DateTimeFormatInfo)
<a name="1454746877" />

 Converts the DateTime value to a long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a long date time string.

### ToLongTimeString(DateTime)
<a name="-549315712" />

 Converts the DateTime value to a long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a long time string.

### ToLongTimeString(DateTime,Globalization.CultureInfo)
<a name="433329437" />

 Converts the DateTime value to a long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a long time string.

### ToLongTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="1679202463" />

 Converts the DateTime value to a long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a long time string.

### ToMonthDayString(DateTime)
<a name="-1299616649" />

 Converts the DateTime value to a month day string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a month day string.

### ToMonthDayString(DateTime,Globalization.CultureInfo)
<a name="-873442744" />

 Converts the DateTime value to a month day string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a month day string.

### ToMonthDayString(DateTime,Globalization.DateTimeFormatInfo)
<a name="908813585" />

 Converts the DateTime value to a month day string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a month day string.

### ToMonthString(DateTime)
<a name="71563412" />

 Converts the DateTime value to a month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a year month string.

### ToMonthString(DateTime,Globalization.CultureInfo)
<a name="-1900242736" />

 Converts the DateTime value to a month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a year month string.

### ToMonthString(DateTime,Globalization.DateTimeFormatInfo)
<a name="739283718" />

 Converts the DateTime value to a month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to year month string.

### Tomorrow(DateTime)
<a name="1413134623" />

 Adds a day to the given date time value.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to increase. |
 Tomorrow date at same time.

### ToShortDateLongTimeString(DateTime)
<a name="-814053611" />

 Converts the DateTime value to a short date long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a short date long time string.

### ToShortDateLongTimeString(DateTime,Globalization.CultureInfo)
<a name="-1827352686" />

 Converts the DateTime value to a short date long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a short date long time string.

### ToShortDateLongTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="2007522002" />

 Converts the DateTime value to a short date long time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a short date long time string.

### ToShortDateString(DateTime)
<a name="-469332204" />

 Converts the DateTime value to a short date string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a short date string.

### ToShortDateString(DateTime,Globalization.CultureInfo)
<a name="1227333447" />

 Converts the DateTime value to a short date string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a short date string.

### ToShortDateString(DateTime,Globalization.DateTimeFormatInfo)
<a name="-1888077109" />

 Converts the DateTime value to a short date string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a short date string.

### ToShortDateTimeString(DateTime)
<a name="1860549363" />

 Converts the DateTime value to a short date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a short date time string.

### ToShortDateTimeString(DateTime,Globalization.CultureInfo)
<a name="-1320690017" />

 Converts the DateTime value to a short date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a short date time string.

### ToShortDateTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="-2078052542" />

 Converts the DateTime value to a short date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a short date time string.

### ToShortTimeString(DateTime)
<a name="-1245882962" />

 Converts the DateTime value to a short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a short time string.

### ToShortTimeString(DateTime,Globalization.CultureInfo)
<a name="8190820" />

 Converts the DateTime value to a short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a short time string.

### ToShortTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="1270015690" />

 Converts the DateTime value to a short time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a short time string.

### ToSortableDateTimeString(DateTime)
<a name="1983512977" />

 Converts the DateTime value to a sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a sortable date time string.

### ToSortableDateTimeString(DateTime,Globalization.CultureInfo)
<a name="269436069" />

 Converts the DateTime value to a sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a sortable date time string.

### ToSortableDateTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="-227889078" />

 Converts the DateTime value to a sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a sortable date time string.

### ToUniversalSortableDateTimeString(DateTime)
<a name="-1656459975" />

 Converts the DateTime value to a universal sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a universal sortable date time string.

### ToUniversalSortableDateTimeString(DateTime,Globalization.CultureInfo)
<a name="-1401725310" />

 Converts the DateTime value to a universal sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a universal sortable date time string.

### ToUniversalSortableDateTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="1118926787" />

 Converts the DateTime value to a universal sortable date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a universal sortable date time string.

### ToUniversalSortableLongDateTimeString(DateTime)
<a name="-1558411630" />

 Converts the DateTime value to a universal sortable long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a suniversal sortable long date time string.

### ToUniversalSortableLongDateTimeString(DateTime,Globalization.CultureInfo)
<a name="540695439" />

 Converts the DateTime value to a universal sortable long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a universal sortable long date time string.

### ToUniversalSortableLongDateTimeString(DateTime,Globalization.DateTimeFormatInfo)
<a name="786056069" />

 Converts the DateTime value to a universal sortable long date time string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to a universal sortable long date time string.

### ToYearMonthString(DateTime)
<a name="1447831289" />

 Converts the DateTime value to a year month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
 The given value converted to a year month string.

### ToYearMonthString(DateTime,Globalization.CultureInfo)
<a name="-829134909" />

 Converts the DateTime value to a year month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| culture | Globalization.CultureInfo |  The culture. |
 The given value converted to a year month string.

### ToYearMonthString(DateTime,Globalization.DateTimeFormatInfo)
<a name="-1394015467" />

 Converts the DateTime value to year month string.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The DateTime value to convert. |
| formatInfo | Globalization.DateTimeFormatInfo |  The date time format info. |
 The given value converted to year month string.

### Yesterday(DateTime)
<a name="-229420207" />

 Subtracts a day to the given date time value.

|Name|Type|Description|
|:---|:---|:----------|
| dateTime | DateTime |  The date time to decrease. |
 Yesterday date at same time.