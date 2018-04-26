Case#number - (ScanDuration, ScanSleep, ExpirationTime, DiscountinuosScan, RangingTimeOut)

### Case #1(1,3,5,F,F) - Ranging
- 예상 시나리오 A in - A out - B in - B out

| 번호  | Logfile name  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | Ranging_04-24 14:08:48.txt | △ | A in – A out – B in – B out – B in – B out |
| 2 | Ranging_04-24 14:10:10.txt | ○ | A in – A out – B in – B out |
| 3 | Ranging_04-24 14:11:43.txt | ○ | A in – A out – B in – B out |
| 4 | Ranging_04-24 14:12:49.txt | Ⅹ | Ⅹ - Ⅹ – B in – B out |
| 5 | Ranging_04-24 14:14:21.txt | ○ | A in – A out – B in – B out |
| 6 | Ranging_04-24 14:15:39.txt | ○ | A in – A out – B in – B out |
| 7 | Ranging_04-24 14:16:39.txt | △ | A in – B in – A out – B out – B in – B out |
| 8 | Ranging_04-24 14:17:53.txt | ○ | A in – A out – B in – B out |
| 9 | Ranging_04-24 14:19:05.txt | ○ | A in – A out – B in – B out |
| 10 | Ranging_04-24 14:20:24.txt | Ⅹ | A in – A out - Ⅹ - Ⅹ

### Case #2(1,1,5,F,F) - Ranging
- 예상 시나리오 A in - A out - B in - B out

| 번호  | Logfile name  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | Ranging_04-24 15:55:58.txt | X | A in – A out – X – X |
| 2 | Ranging_04-24 15:57:31.txt | X | A in – A out – X – X |
| 3 | Ranging_04-24 16:02:00.txt | X | A in – A out – X – X |

### Case #3(1,2,5,F,F) - Ranging 
- 예상 시나리오 A in - A out - B in - B out

| 번호  | Logfile name  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | Ranging_04-24 16:06:32.txt | ○ | Ⅹ - Ⅹ – B in – B out |
| 2 | Ranging_04-24 16:07:53.txt | ○ | A in – A out – X – X |
| 3 | Ranging_04-24 16:09:34.txt | ○ | Ⅹ - Ⅹ – B in – B out |
| 4 | Ranging_04-24 16:55:18.txt | ○ | A in – A out – X – X |
| 5 | Ranging_04-24 16:57:02.txt | ○ | A in – A out – B in – B out |
| 6 | Ranging_04-24 16:58:17.txt | ○ | A in – A out – B in – B out |
| 7 | Ranging_04-24 16:59:30.txt | X | A in – A out – X – X |

### Case #4(1,1,1,F,F) - Ranging 
- 예상 시나리오 A in - A out - B in - B out

| 번호  | Logfile name  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | Ranging_04-24 17:26:15.txt | X | A in – A out – X – X |
| 2 | Ranging_04-24 17:27:34.txt | X | A in – A out – X – X |
| 3 | Ranging_04-24 17:29:42.txt | X | A in – A out – X – X |

### Case #5(1,3,60,F,F) - Monitoring
- 예상 시나리오 A in - B in

| 번호  | 경과 시간  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | 0초, 4초 | ○ | A in - B in |
| 2 | 0초, 0초 | ○ | A in - B in |
| 3 | 0초, 0초 | ○ | A in - B in |
| 4 | 0초, 9초 | ○ | A in - B in |
| 5 | 0초, 0초 | ○ | A in - B in |
| 6 | 0초, 0초 | ○ | A in - B in |
| 7 | 0초, 0초 | ○ | A in - B in |
| 8 | 7초, 0초 | ○ | A in - B in |
| 9 | 0초, 5초 | ○ | A in - B in |
| 10 | 0초, 0초 | ○ | A in - B in |

- Max time = 9sec
- Avg time = 25sec / 20 = 1.3sec

### Case #6(1,1,60,F,F) - Monitoring
- 예상 시나리오 A in - B in

| 번호  | 경과 시간  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | 10초, 0초 | ○ | A in - B in |
| 2 | 4초, 20초 | ○ | A in - B in |
| 3 | 20초, 10초 | ○ | A in - B in |

- Max time = 20sec
- Avg time = 64 / 6 = 10.7sec

### Case #7(1,10,60,F,F) - Monitoring
- 예상 시나리오 A in - B in

| 번호  | 경과 시간  | 결과  | 시나리오  |
|:----:|:---:|:----:|:---|
| 1 | 7초, 0초 | ○ | A in - B in |
| 2 | 0초, 9초 | ○ | A in - B in |
| 3 | 3초, 0초 | ○ | A in - B in |
| 4 | 0초, 7초 | ○ | A in - B in |
| 5 | 0초, 0초 | ○ | A in - B in |
| 6 | 8초, 1초 | ○ | A in - B in |
| 7 | 0초, 17초 | ○ | A in - B in |
| 8 | 2초, 10초 | ○ | A in - B in |
| 9 | 0초, 19초 | ○ | A in - B in |
| 10 | 0초, 2초 | ○ | A in - B in |

- Max time = 19sec
- Avg time = 88sec / 20 = 4.4sec