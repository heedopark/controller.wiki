Welcome to the controller wiki!

# Factory Protocol

## API Interface
   * UART Interface
      * 9600bps - No Parity - 8bit - 1Stopbit
      * Controller PC -> Module to check
           * 0x01 0x80 0x55 0xaa 4개 byte를 지속적으로 전송함
           * Factory Mode시 Uart Packet은 더 이상 체크하지 않음
      * Module -> Controller PC
           * VBat / X1 / X2 / Y1 / Y2 / Boost_Mo / VRef
               * 50ms 간격으로 전송
           * Packet Format
                $vbat,boost,vref,org,0
               * vbat,boost,vref 는 전압값에 대한 ADC read Value
               * org는 hall IC status 1 -> High, 0 -> Low
               * _x1,x2,y1,y2 는 모터 전압출력값 1 -> High, 0 -> Low_

## Result 
   * x1,x2,y1,y2는 순차적으로 값 전송
      ex) 1,0,0,0  > 0,1,0,0  >  0,0,1,0  > 0,0,0,1  > 1,0,0,0  > ...
      다른 값이 나오는 경우에 Error Check
   * vbat
      예상 최저~최고 값 Error Check
   * vref
      입력되는 값 범위 체크
      Controller PC에서 vref 값을 DAC로 0 ~ 3.3 볼트 범위안에서 변경함
      * 100ms 단위로 DAC값을 아래와 같이 변경함(단위 Volt)
          0.1  > 0.5  > 1.0  > 1.5  > 2.0  > 2.5  > 0.1  > ...
      * 입력된 vref 와 DAC 출력값을 비교해서 Error Check
   * boost
       입력값은 고정된 값으로 함( 12Volt)
       * 고정값에 대한 ADC Check
       * <Voltage Boost Up> 회로를 추가할 수 있다면,
          boost On/Off를 제어해서 Error Check

# Factory Mode 
  
## Board
  * http://www.easyflow.co.kr/Product/View.aspx?ID=277 (+More Information)
  * https://www.devicemart.co.kr/1376950

## General Information
  * LD1 COM:
      LD1 default status is red. LD1 turns to green to indicate that communications are in
      progress between the PC and the ST-LINK/V2.
  * LD2 PWR:
      The red LED indicates that the board is powered.
  * User LD3:
      The green LED is a user LED connected to the I/O PG13 of the STM32F429ZIT6.
  * User LD4:
      The red LED is a user LED connected to the I/O PG14 of the STM32F429ZIT6.
  * User LD5:
      The green LED indicates when VBUS is present on CN6 and is connected to PB13 of
      the STM32F429ZIT6.
  * User LD6:
      The red LED indicates an overcurrent from VBUS of CN6 and is connected to the I/O
      PC5 of the STM32F429ZIT6.
***
* B1 USER:
User and Wake-Up button connected to the I/O PA0 of the STM32F429ZIT6.
* B2 RESET:
The push-button connected to NRST is used to RESET the STM32F429ZIT6.
