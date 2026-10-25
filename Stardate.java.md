# Basic Description


# Global Variables
## `zeroDayGreg`
- Type: `LocalDateTime`
- Privacy: `private`
- Mutability: final
- Default value: August 13th, 1970 @ 0h00m00s

## `zeroDayJules`
- Type: `LocalDateTime`
- Privacy: `private`
- Mutability: final
- Default value: July 31st, 1970 @ 0h00m00s

## `Datum`
- Type: `ArrayList<String>`
- Privacy: 
- Mutability: mutable
- Default value: No Default value. Formatted as [year, days, hours, ".", minutes, seconds]
#### Purpose


## `todayGreg`
- Type: `LocalDateTime`
- Privacy: private
- Mutability: mutable
- Default value: null
#### Purpose


## `between`
- Type: `Period`
- Privacy: private
- Mutability: mutable
- Default value: null
#### Purpose
Holds the period object for the time between *zero day* and `this.todayGreg`

## `SF`
- Type: `long[]`
- Privacy: private
- Mutability: final
- Value: {60, 3600, 108000, 38880000}
#### Purpose
Holds unit factors for converting between and calculating stardate units.

## `GF`
- Type: `long[]`
- Privacy: private
- Mutability: final
- Value: {60, 3600, 86400, 31536000}
#### Purpose
Holds unit factors for converting between and calculating Gregorian calendar units.

# Methods
### Constructor
#### Description
- Return type: void
- Privacy: public
- Parameter(s): `boolean now`

#### Process of operations
1. Initialize `this.datum` with a constructor call to `ArrayList<String>();`
2. Create a `LocalDate` object named `rightNowGreg` equal to `LocalDate.now()`
3. Create a `LocalDate` object named `startingGreg` equal to `LocalDate.of(1970, 8, 13)`
4. Set `this.between` to equal the time period between `startingGreg` and `rightNowGreg`
5. Convert `this.between` to the Julian calendar by subtracting 12 days. 
   - 12 not 13 because the returned value doesn't include the more recent date but does include the first
6. Call `this.setDatum()' passing `this.calcStardate(true)` to get the current stardate for the current moment.

***

## Setters and Getters
### `setDatum()`
#### Description
- Return type: `void`
- Privacy: public
- Parameter(s): `ArrayList<String> when`


#### Process of operations
1. 


### `getGreg()`
#### Description
- Return type: `LocalDateTime`
- Privacy: public
- Parameters: none

Returns `this.todayGreg`

## Formatters

## Calculation Overseers
### calcStardate()
#### Description
- Return type:
- Privacy:
- Parameter(s): 


#### Process of operations
1. 
## Calculation *Steps*
