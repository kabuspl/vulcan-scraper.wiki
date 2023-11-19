## constructor
Constructor accepts 3 parameters: *username*, *password* and *symbol*. Every parameter is required.  
You can get symbol from Vulcan login page url:  
![obraz](https://github.com/kabuspl/vulcan-scraper/assets/59837830/f436af51-9d65-48f7-bcc9-2f7c6dcfa4b9)

## <ins>async</ins> login(options: LoginOptions)
Login method accepts optional parameter *options*.  
In options you can currently only specify whether library should automatically refresh session to prevent logout.  
```ts
export interface LoginOptions {
    /**
     * Automatically refresh session to prevent logout.
     *
     * If set to `true` interval is created that runs VulcanHandler.refreshSession() every 900s (15min), this interval may prevent your app from closing. It is cleared when you call .logout().
     *
     * If `false` you need to manually call VulcanHandler.refreshSession() every ~15 minutes but your app will not be prevented from closing.
     */
    autoRefresh: boolean
}
```
If you don't provide your own *options* the default values are used:
```ts
{
    autoRefresh: true
}
```

## <ins>async</ins> logout()
Clears session refresh interval, clears cookie jar and sets VulcanHandler state to *not logged in*.

## <ins>async</ins> refreshSession()
Fetches `/RefreshSession` endpoint to prevent logging out. Not required to be run manually if *autoRefresh* login option is set to `true`

## getCurrentPeriod(): PeriodResponse
Returns current period (semester/'okres') from currently selected register. Currently doesn't convert to more "readable" format and returns raw data returned by vulcan api.

## getStudentGrades(): Grades
Returns object containing all subjects and their grades only for current student. Parsed to more readable format than response from vulcan.

## getClassGrades(): ClassGrades
Similar to previous method but returns grades of whole class ("Uczeń na tle klasy"). Every subject has 6 properties which are equivalent of 1-6 school grades. Value of each is number of respective grades in class.

## getStudentInfo(): StudentInfo
Returns object containing information about student and their parents/guardians.