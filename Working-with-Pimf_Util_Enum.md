Represents a enumeration and gives the ability to emulate and create enumeration objects natively in PHP like SplEnum.


    class Month extends Pimf\Util\Enum {
       const __default = self::January;
    
       const January = 1;
       const February = 2;
       const March = 3;
       const April = 4;
     }
    
     echo new Month(Month::June) . PHP_EOL;
    
     try {
     new Month(13);
     } catch (UnexpectedValueException $uve) {
      echo $uve->getMessage() . PHP_EOL;
     }
    
 
Inherited from sub-classes to create enum-like objects. Functions can then type hint to require a certain enum value. All child classes must have a **__default** constant, and one or more constants representing the enum values. The values of the constants must be integers.

 