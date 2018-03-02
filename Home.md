Welcome to the RTIMULib-Arduino wiki!！
使用參考 https://github.com/jordandcarter/RTIMULib-Arduino

1. 將 RTIMULib-Arduino/RTIMULib-Arduino/libraries 的資料複製到 ~/Arduino/libraries
2. 依照 RTIMULib-Arduino/ArduinoBNO055/ArduinoBNO055.ino說明，修改 libraries/RTIMULib/RTIMULibDefs.h 
*  #define BNO055_28 // BNO055 at address 0x28
> //  *** Important ***
//  To use this sketch, either BNO055_28 or BNO055_29 must be uncommented out and
//  all other IMUs commented out in libraries/RTIMULib/RTIMULibDefs.h.
//  This sketch uses the BNO055's fusion results.
3. 執行ArduinoBNO055.ino