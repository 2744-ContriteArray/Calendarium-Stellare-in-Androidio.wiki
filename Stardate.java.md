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
- Return type: `void`
- Privacy: public
- Parameter(s): `ArrayList<String> when`
#### Description

#### Process of operations
1. 


### `getGreg()`
- Return type: `LocalDateTime`
- Privacy: public
- Parameters: none
#### Description
Returns `this.todayGreg`

## Formatters

## Calculation Overseers
### `calcStardate()`
- Return type:
- Privacy:
- Parameter(s): 
#### Description

#### Process of operations
1. 

### `conv2Greg()`
- Return type: 
- Privacy: 
- Parameter(s): 
#### Description

#### Process of operations
1. 


## Calculation *Steps*
### `conv2Gstep()`
- Return type: `long`
- Privacy: private
- Parameter(s): `int[] S_n`, `int iter`
#### Description
Acts as a step along the recursive process of calculating the Gregorian date from S_t (Total seconds in the period).

#### Process of operations
1. 

### `euc2JulesREC()`
- Return type: `int[]`
- Privacy: private
- Parameter(s): `long S_t`, `@NonNull int[] jules`, `int iter`
#### Description
Acts as a step along the recursive process of calculating the Julian date from S_t (Total seconds in the period).

#### Process of operations
1. 

### `euc2StarREC()`
- Return type: `int[]`
- Privacy: private
- Parameter(s): `long S_t`, `int[] stellaris`, `int iter`
#### Description
Acts as a step along the recursive process of calculating the Stardate from the S_t (Total seconds in the period).

#### Process of operations
1. 
