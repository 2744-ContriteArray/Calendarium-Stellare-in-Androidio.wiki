# Basic Description


# Global Variables
## `zeroDayGreg`
- Type: `LocalDateTime`
- Privacy: `private`
- Mutability: final
- Value: 

## `zeroDayJules`
- Type: `LocalDateTime`
- Privacy: `private`
- Mutability: final
- Value: 

## `Datum`
- Type: `ArrayList<String>`
- Privacy: 
- Mutability: mutable
- Value: No Default value. Formatted as [year, days, hours, ".", minutes, seconds]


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
### calcStardate()
#### Description
- Return type:
- Privacy:
- Parameter(s): 


#### Process of operations
1. 

## Formatters

## Calculation Overseers

## Calculation *Steps*
