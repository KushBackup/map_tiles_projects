# GPS L76K Debugging Guide - Getting 0,0 Coordinates

## Quick Checklist

### 1. **Physical Connections**
- Verify wiring:
  - GPS TX → ESP32 GPIO 3 (RX)
  - GPS RX → ESP32 GPIO 5 (TX)
  - VCC → 5V or 3.3V
  - GND → GND
  - **Antenna connected properly** (crucial!)

### 2. **Monitor Serial Output**
Build and flash, then open monitor to see debug logs:
```
idf.py -p COMX monitor
```

### 3. **What to Look For in Logs**

#### **A. UART Initialization** (Should see):
```
GPS_L76K: Initializing L76K GNSS module...
GPS_L76K:   UART: UART2
GPS_L76K:   TX Pin: GPIO5
GPS_L76K:   RX Pin: GPIO3
GPS_L76K:   Baud Rate: 9600
GPS_L76K:   Buffer Size: 2048
```

#### **B. UART Data Reception** (Should see):
```
GPS_L76K: 📡 UART RX: 67 bytes
GPS_L76K: 📡 UART RX: 112 bytes
```
**If you DON'T see this:**
- GPS is not sending data OR
- Wrong baud rate OR
- Wrong pins OR
- Antenna not connected

#### **C. NMEA Sentences** (Should see):
```
GPS_L76K: NMEA: $GNGGA,123456.000,,,,,0,00,99.99,,,,,,*56
GPS_L76K: NMEA: $GNRMC,123456.000,V,,,,,,,290126,,,N*4A
GPS_L76K: NMEA: $GNGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*2E
GPS_L76K: NMEA: $GPGSV,1,1,00*79
```
**If you DON'T see valid NMEA:**
- Checksum errors OR
- Corrupted data OR
- Baud rate mismatch

#### **D. Checksum Validation**
If you see:
```
GPS_L76K: ❌ Invalid checksum: ... (expected: XX, got: YY)
```
**This means BAUD RATE IS WRONG!**
- L76K default is 9600 baud
- Try checking if your module was configured differently

#### **E. No GPS Fix Yet** (Normal at first):
```
GPS_L76K: ✅ Parsing GGA
GPS_L76K:   Lat:  ->  0.00000000
GPS_L76K:   Lon:  ->  0.00000000
GPS_L76K:   Fix Quality: 0 (Valid: NO)
GPS_L76K:   Satellites: 0
```

#### **F. Valid GPS Fix** (After 30-60 seconds outdoors):
```
GPS_L76K: ✅ Parsing RMC
GPS_L76K:   RMC Status: 'A' (Active)
GPS_L76K: ✅ Parsing GGA
GPS_L76K:   Lat: 2232.4682 N -> 22.54113667
GPS_L76K:   Lon: 11404.6748 E -> 114.07791333
GPS_L76K:   Fix Quality: 1 (Valid: YES)
GPS_L76K:   Satellites: 8
```

## Common Issues & Solutions

### Issue 1: NO UART data received
```
// Add this temporary code to test UART directly:
uint8_t test_buf[128];
int len = uart_read_bytes(UART_NUM_2, test_buf, 128, pdMS_TO_TICKS(1000));
ESP_LOGI("TEST", "Read %d bytes", len);
if (len > 0) {
    ESP_LOG_BUFFER_HEXDUMP("TEST", test_buf, len, ESP_LOG_INFO);
}
```

### Issue 2: Checksum Errors
- **Baud rate mismatch!**
- Try 115200 if L76K was previously configured
- Check if you have LC76G instead (uses 115200 by default)

### Issue 3: Empty NMEA fields (0,0 coordinates)
- GPS doesn't have a fix yet
- **Go outdoors** with clear sky view
- Wait 30-60 seconds (cold start)
- Check antenna orientation (label side down)

### Issue 4: RMC Status shows 'V' (Void)
```
GPS_L76K:   RMC Status: 'V' (Void)
```
- No satellite fix
- Indoor/obstructed location
- Antenna issue

## Test Commands

### Verify Pins Are Correct
Add to your code temporarily:
```c
ESP_LOGI("TEST", "Checking GPIO 3 level: %d", gpio_get_level(GPIO_NUM_3));
ESP_LOGI("TEST", "Checking GPIO 5 level: %d", gpio_get_level(GPIO_NUM_5));
```

### Force NMEA Output (send to GPS)
```c
const char* test_cmd = "$PCAS03,1,1,1,1,1,0,0,0,0,0,,,,0*02\r\n";
uart_write_bytes(UART_NUM_2, test_cmd, strlen(test_cmd));
```

### Check if L76K is responding (query firmware)
```c
const char* ver_cmd = "$PCAS06,0*1A\r\n";
uart_write_bytes(UART_NUM_2, ver_cmd, strlen(ver_cmd));
```

## Expected Timeline

- **0-5 seconds**: UART initialized, waiting for data
- **5-10 seconds**: NMEA sentences start appearing
- **10-30 seconds**: Satellites being tracked (Fix Quality still 0)
- **30-60 seconds**: First fix (indoors may take longer or fail)
- **After fix**: Valid coordinates appear

## Quick Fix Attempts

1. **Try outdoors first** - GPS indoors often fails
2. **Check antenna connection** - Most common issue
3. **Verify baud rate 9600** - L76K default
4. **Swap TX/RX** - Maybe wires crossed
5. **Power cycle** - GPS might be in weird state

## Still Not Working?

Share these log sections:
1. GPS initialization log
2. First 10 NMEA sentences received
3. Any checksum error messages
4. Whether UART data is being received at all
