Based on [Faker](https://github.com/stympy/faker) we have develop random generators that will produce random messages for you. So far, we have developed the following generators:

* Name generation:
```
  fullname() → Paul Brown
  middleName() → George Michael
  firstName() → Steven
  lastName() → Robinson
```
* Number generation:
```
  number(2) → 23
  number(2,Positive) → 23
  decimal(2) → 23.45
  decimal(2,Negative) → -45.89
  decimal(2,4) → 45.7568
  decimal(3,2,Positive) → 354.89
  numberInRange(1,9) → 2
  decimalInRange(1,9) → 2.6034840849740117
```
* Geolocation generation:
```
  geolocation() → (40.493556, -3.566764, Madrid)
  geolocationWithoutCity() → (28.452717, -13.863761)
  city() → Tenerife
  country() → ES
```
* Timestamp generation:
```
  dateTime("1970-1-12" ,"2017-1-1") → 2005-03-01T20:34:30.000+01:00
  time() → 15:30:00.000+01:00
```
* Email generation:
```
  address(fullname) → paulbrown@gmail.com
```
* Music generation:
```
  playedSong() → {"song": "Shape of You", "artist": "Ed Sheeran", "album": "Shape of You", "genre": "Pop"}
```
See below a twirl template example to better understand how these generators should be used in the khermes configuration:



