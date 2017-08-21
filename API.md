<a name="SDS011Wrapper"></a>

## SDS011Wrapper
**Kind**: global class  

* [SDS011Wrapper](#SDS011Wrapper)
    * [new SDS011Wrapper(portPath)](#new_SDS011Wrapper_new)
    * [.close()](#SDS011Wrapper+close)
    * [.query()](#SDS011Wrapper+query) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.setReportingMode(mode)](#SDS011Wrapper+setReportingMode) ⇒ <code>Promise</code>
    * [.getReportingMode()](#SDS011Wrapper+getReportingMode) ⇒ <code>Promise</code>
    * [.setSleepSetting(shouldSleep)](#SDS011Wrapper+setSleepSetting) ⇒ <code>Promise</code>
    * [.getVersion()](#SDS011Wrapper+getVersion) ⇒ <code>Promise.&lt;string&gt;</code>
    * [.setWorkingPeriod(time)](#SDS011Wrapper+setWorkingPeriod) ⇒ <code>Promise</code>
    * [.getWorkingPeriod()](#SDS011Wrapper+getWorkingPeriod) ⇒ <code>Promise.&lt;Number&gt;</code>

<a name="new_SDS011Wrapper_new"></a>

### new SDS011Wrapper(portPath)
Open sensor.


| Param | Type | Description |
| --- | --- | --- |
| portPath | <code>string</code> | Serial port path |

<a name="SDS011Wrapper+close"></a>

### sdS011Wrapper.close()
Close open connection and cleanup.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
<a name="SDS011Wrapper+query"></a>

### sdS011Wrapper.query() ⇒ <code>Promise.&lt;object&gt;</code>
Query sensor for it's latest reading.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Resolved with PM2.5 and PM10 readings. May be rejected if sensor fails to respond after a number of internal retries.  
<a name="SDS011Wrapper+setReportingMode"></a>

### sdS011Wrapper.setReportingMode(mode) ⇒ <code>Promise</code>
Set reporting mode. This setting is still effective after power off.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise</code> - Resolved when mode was set successfully. May be rejected if sensor fails to respond after a number of internal retries.  

| Param | Type | Description |
| --- | --- | --- |
| mode | <code>&#x27;active&#x27;</code> \| <code>&#x27;query&#x27;</code> | active: data will be emitted as "data" event, query: new data has to requested manually @see query |

<a name="SDS011Wrapper+getReportingMode"></a>

### sdS011Wrapper.getReportingMode() ⇒ <code>Promise</code>
Get reporting mode.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise</code> - Resolved with either 'active' or 'query'. May be rejected if sensor fails to respond after a number of internal retries.  
<a name="SDS011Wrapper+setSleepSetting"></a>

### sdS011Wrapper.setSleepSetting(shouldSleep) ⇒ <code>Promise</code>
Switch to sleep mode and back. Fan and laser will be turned off while in sleep mode. Any command will wake the device - however this was not documented.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise</code> - Resolved when operation completed successfully. May be rejected if sensor fails to respond after a number of internal retries.  

| Param | Type | Description |
| --- | --- | --- |
| shouldSleep | <code>boolean</code> | whether device should sleep or not |

<a name="SDS011Wrapper+getVersion"></a>

### sdS011Wrapper.getVersion() ⇒ <code>Promise.&lt;string&gt;</code>
Read software version. It will be presented in "year-month-day" format.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise.&lt;string&gt;</code> - - Resolved with sensor firmware version. May be rejected if sensor fails to respond after a number of internal retries.  
<a name="SDS011Wrapper+setWorkingPeriod"></a>

### sdS011Wrapper.setWorkingPeriod(time) ⇒ <code>Promise</code>
Set working period of the sensor. This setting is still effective after power off.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise</code> - Resolved when period was changed successfully. May be rejected if sensor fails to respond after a number of internal retries.  

| Param | Type | Description |
| --- | --- | --- |
| time | <code>number</code> | Working time (0 - 30 minutes). Sensor will continuously work when set to 0. |

<a name="SDS011Wrapper+getWorkingPeriod"></a>

### sdS011Wrapper.getWorkingPeriod() ⇒ <code>Promise.&lt;Number&gt;</code>
Get current working period.

**Kind**: instance method of [<code>SDS011Wrapper</code>](#SDS011Wrapper)  
**Returns**: <code>Promise.&lt;Number&gt;</code> - Resolved with current period setting. May be rejected if sensor fails to respond after a number of internal retries.  
