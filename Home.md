Welcome to the Networking wiki!
**

Step 1. Connect the switch to the computer using a standard 9-pin serial cable.

The Cisco DB9 to RJ45 Console Cable also supports console connections, but only if the switch has an RJ45 Console port. An RJ45 Console port resembles an Ethernet port and is labeled CONSOLE on the back of the switch.

Newer laptops don’t have Serial ports on them, so in this case you have to use a USB to Serial adapter. When plugging that into a computer it assigns a COM port number to it that is not COM1. If this is the case for you, you need to know where to look to find the correct COM port number when setting up the connection with PuTTY. Right-click on the Windows logo/Start menu and click on Device Manager to open it.

![](https://lh4.googleusercontent.com/vTetttSao1uN3ZpdKHDzzMQErGVgaUNXdaHQAhcQEt-N1N9H_TcFzEIIJoFyRFsuJxLJmm6_M35X4Y-GXijqlbM4yO5RLrBC2f8WVLAah8u6ckhh_3FofxpIhkjtQCMr815fVYpw2p4B-m3TIITPc3c8fyaU9w37B8eAvDZ6m9GpP0eflMXqB_2S9A)

In the Device Manager, you would look to see what COM port is given to the USB adapter. In this case you would need to use COM4 for the Serial line to make the connection.

  ![](https://lh5.googleusercontent.com/22pinYofDji6fJmmFCYvy3cgen7Abf1iKY_P-lg1CoeHh1qk2H5OVFN60guR5rFPI10SONq8hE16SgzeYaO5-K-XCdwUaUJBfD1q4kffecb3XWBYTD0aPPmny8w_s_ylsI43Q5ZOkHOcXFe0CTtqIBrWcONdIZ8BrrrrCAxm92W8GNg20PMxh85_XA) ![](https://lh5.googleusercontent.com/ny5Uucugsh81-LHhBsxslGc634bDfRFlrb-QxnHitgngvzT8rHEzCFroTtE8SuSbhqjsh2VDd82wAyF1nDL2wngIODWnqlKRul2dxPfyM7DhTBZB8mtfP-F1s7aE2nyjg3Y_foouXvJMvOfwHY4bm6S1IkRfIUlbXs-jQ5Uesjmxn5OHllHU2nVOow) ![](https://lh6.googleusercontent.com/5BIYefo3mYz1sJOL3clS1tVExOY4H6OdVFUpgWMkHvnhLyQfd2cCObRWL7u9eXg9RjN4O-uB6w1zLBCchJ1AirsnomK0Wy4bNHK5QLpY4e55IytkGLqx0udKWnHaKz84X-LyEqa6hhHVZjUuWc21SzqyUSEpCw1kAK58YQgP_DdRiVYyo5WbDy1eCQ)

Step 2. Open the PuTTY application. The PuTTY Configuration window opens:

![](https://lh6.googleusercontent.com/ZjSj_BDpu_Pe5HE9aRAFU0CWFAHDcJgk_5wmpx8ejvCTTBbOdgA9mtJlyCLwVMwQqb3-8JHnT85JDryJGxrJmU9ZZWenGOa1rCx5LmW-pzjrkmF74JQAsgjANHVcrYAv0WhpTIx4zBFmNn_N4bvbdVMJXPa248F7KVefgKwsK1wyptEcjbgFJQ7aig)

Step 3. Under the Connection Type field, click the Serial radio button.

![](https://lh4.googleusercontent.com/rVXUan5ZlzGON5a84HPZEl1tYMkP20bHdhmb4r3gJL3mVsblVWAiY1bjsQH-_phTLB5VBdX2aKfqYUjqAKluqgHzHQQfXCnFtvfBVNaoX4rSQiH9-wo2THIiLjjU46H51zQM2p5jlU4wK882QNiPP9KQWTI0M-vYhTNi5Sb52DUYtsRrVc1RJ4pt3A)

Step 4. In the Category navigation field, choose Serial.

![](https://lh6.googleusercontent.com/ws_FjXXzFtbd0Ml0im0u8-726vw-Znds4YSbs5a2rxoZlg_adNP35WHUDeZJGOrju6FWwleGuAmCHhJUn3hysn00ynSDgbkJ8ybidRqzZrG-sMytbeYOKngCIG8OD1A9w9cXxPMXGXSBCOO_kCV85z2scFdu8P5y_yScedeWJKihkGoi0FI6PTAK4Q)

The Options controlling local serial lines page opens:

![](https://lh3.googleusercontent.com/zF5EMvGxrCAZTuhmJCyVlPxtA8sZd8AI36D09dpapekRtecX8G-H4IHWkHAw4sNzRtCddrb8YbpSJTFg3YE_ga65j7AtTRNRFNOlN5sDY6kkpT0Zpfy9yGY3HMQiIgR5U4-B9im7CbvDhRSn_FsqUxk7udbN17OfPd82Lb89rHbR6cWjIySYzWHGRg)

Step 5. In the Serial line to connect to field, enter the COM port that your device is connected to. The default COM port is COM1.

![](https://lh3.googleusercontent.com/K9Td2B-IwVO2D8SA0_HNe4QrL_3CJdSBsKAsz77aa0Sra-u_i2qvdgTFR6v1i5lIKDG2ZI7hRiwqlB1YP-n94qwWYGTMoS11fZ1CxsqxyEgdRDL09As-2V_7baQxd1N8qHWN1jmMEjTWg85VNn_AUO1h7SS1YbbcLVR3escCneNgvMx0IzS6dNtpLw)

Step 6. In the Speed (baud) field, enter the digital transmission speed that is compatible with the switch. For 300 and 500 Series Managed Switches, the speed must be set to 115200.

![](https://lh4.googleusercontent.com/U1rYwhGzznF0ioweIiUM8M2v5wDP-IMrQ4S1NMASSg0kdlLBufYwAcinAjAZ8LVFkII5eYJhQhmqJjA3pE8fzKI06nbcW23Hp_Jkg3Kzcq3EvU3nwixzSL1MW8R9IH-E34SMivuM09YezNW9rcM-1bwpclVrd26XWdbOCeYMGmEzIp5usYYUmCVxvQ)

Step 7. In the Data bits field, enter the number of data bits used for each character. The recommended value is 8.

![](https://lh6.googleusercontent.com/8Px7TAZ8zSO4azBqK2vaj-7Rn0nShcrg04Rwl1AB7cf8CHgTCcwOeuS48UIxNlCzuciKPjUx9-YabaM7TKLiLbMx9NPgfXPTTmxI_Vl6ZnXsTOeGX7fFOjmbs1u8ujzqMaFSf0vA314-NKFibhkMP7uo2BEbL9xK2FD2lt1k9WN_vh5-HcpqPHgRiA)

Step 8. In the Stop bits field, enter the number of bits to be sent at the end of every character. The stop bit informs the machine that it has reached the end of a byte. The recommended value is 1.

![](https://lh6.googleusercontent.com/zXAc0kMgWhurxvdZggVM4rIia5ZvUBsjjfSCukof5mUaealpHGC0UKQDP5Q2mXDaMnsHniF_7QHETOTpjMnfrDZf44Km699XImsWWVA1NY0W6LZfmJlLpQ4KhJYT23qLG_rabr8LQBJwfoWoxPSxx0HfSi-Ox1XTWslRIpT8xmAb7czVT_lCtySS-w)

Step 9. In the Parity drop-down menu, select the method of detecting errors in transmission. The recommended method for detecting errors in transmission is None.

![](https://lh6.googleusercontent.com/ul_pXNkPHhpmDL_BOeQ08P69gl8hPd5Jw6T7FFAM_BRSXEhAr9dBOHabp2xl61UiG5tCYx9cjcxCH3ka3xi_aw9cM5kxq8Bu4J617HKmPej09RW-oVhnJC1mABGAyqf86ikPcQ98fY-pCS1YVcFfMurwU9lULVIb628711SrDCSxeiRSPc9caXZF_Q)

Step 10. In the Flow Control drop-down menu, select the method of preventing data overflow. The recommended method for preventing data overflow is None.

![](https://lh3.googleusercontent.com/la_znxK9fM-KAwcWcz40I3Yy5YemXn2FE6BNBc3J8DLsCyHsSTzV5XGcJH8AC2IzsT2E-oYE6bOKPxDTbRnorocwSaJq0FQn8v4Z_KK-OlaLAKOxezDc6OSxEdXT6n6d1FUQFlyCxca5t1ecnI2Q5Wd_LnJIvdTl8qHNn7odTYwWPuqO9VxOb4QAGQ)

Step 11. (Optional) In order to save the connection settings for future use, go to the Category navigation pane and choose Session. If you do not wish to save the connection settings, skip to Step 14.

![](https://lh3.googleusercontent.com/au8vmRxMKzV1_FkP--uPgajXwc3lnLEKKoDnrpN248PAKdjmhbBeinAQ-kU9Po-vayAmdW_Kvj3jsCqk33sKevnKfdV9QnYUe9Mkr05PeA19NlgHsk-euX9AUBViiQrC8s5G1j1kvOvOe8YCHrecvaGUFDeaXgmp6dcBJe3_cnoBVszlHTyEP6McmQ)

Step 12. Under the Saves Sessions field, enter a name for the settings to be saved as.

![](https://lh3.googleusercontent.com/rspQWAWB28CY24GuVx0FqQwqYX3kspyY67FNoTrA1obQ408NkbbT8Ek0Qx-D4cjLOUDuxkEjc26d5KJDg7D7vHFlLJLL9Tn_p6o2wIleSBekmkKxRnZgMQU6KaWvHL5PcuKsFcFksyfXVPskQB2MW-wjmABx-d4BD-bLXAAsKrnSZSx4rJXBYMU4IA)

Step 13. Click Save.

![](https://lh6.googleusercontent.com/cJC2Ubo28t57uQdP7F51Z5LHDFrDY3HgJAVZlELKiF4rZKEd3NAK8EFlqDOSbGU7RFC_bNT0POVwwib23a8kxvsJj_dJUTZWnvby6hUXq-acQ-abXe004LISLqMi7PgsbXvDZ1JFRcr-PzGmR7BnogSOhUltqeDGrFQ9dhOAQU37mba3MgVPJIZfCQ)

Step 14. Click Open.

![](https://lh3.googleusercontent.com/iJ6cX3WfCCkVsiVmuKBm1DjtOu9aRrxVRNZCEY542vAP437ynZlrtQtZhyoZ2rocFtZ4DJng_VR6kfzoxZCdQj6H5BrX24t5g28HQ2uquRRtOrkGdU3Ah3zRfS7pzvIjgoPlOZdHSBzzEjFl5onNPEGfcuafxV6JlQw-1NB82-GuGpFw6I5RXu3NAw)

The COM1 – PuTTY console window opens.

Step 15. Hit Enter on the keyboard to activate the Command Line Interface (CLI). The log in prompt is displayed:

![](https://lh4.googleusercontent.com/s7VfggUOtzpzh5QZGijqdHkK6rerNFJLwRn0ajm2v1FSHg2etdckKTETae36vlQ8xFYvxwSbCwzGb3W6xSim1xyNSKghY6oBfzi7eNwKCV6301jsNDkRux6viMal2t-jbhpegSH0OVcChXqMp9zprrH69uV0YQbmTEgs5AJp9OjZndiidutXRITf8g)

Step 16. Enter the User Name. The default username is cisco.

![](https://lh6.googleusercontent.com/vCa1T9ZkNPMBLcK7cg54AknJs3MxR5cwAWKEkfW2K3ckbA_ct852OahgLqf7gysvdVzx0jJ3c83CAt6Z2h5uvVCNL9w1JoCFgwY11hHPXcAvCb5a-WkNCO88G4aU3kgFkkEnCsSRtKLB0zRvzCIX7a0gi4bi-vTXQuFFGba_4tS8ht1I4598Vae7ug)

Step 14. Enter the Password. The default password is cisco.

![](https://lh5.googleusercontent.com/8uN2F9lXt7rq94Wsa7PXHGI7WmrBVqoQQh0PVV4R1MfI8Gg1mlFju0wfQShly7m-ZwnKhUiBoQ9MLjzuqqpkvtaRAKJ8V7lj2mZjBgwEN8uxOmpuqd9aL6_S4uwvENbwwBsdJLUU1_feyDPUqaJnXthiLkFiKbvrm7bnHjGzhwYdf1Q7-hNl65yyXA)

**