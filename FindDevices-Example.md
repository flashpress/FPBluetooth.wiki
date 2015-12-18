1. [Init FPBluetooth library](#init)
1. [Create CentralManager](#Create-CentralManager)

#init
```ActionScript
import ru.flashpress.bluetooth.FPBluetooth;
import ru.flashpress.bluetooth.data.FPBluetoothOptions;

FPBluetooth.demo(this.stage);
var options:FPBluetoothOptions = new FPBluetoothOptions();
FPBluetooth.init(options);
trace('   version:', FPBluetooth.VERSION+'.'+FPBluetooth.BUILD);
trace('   available:', FPBluetooth.available);
trace('   platform:', FPBluetooth.platform);
```

#Create CentralManager
```ActionScript
import ru.flashpress.bluetooth.managers.central.FPCentralManager;
import ru.flashpress.bluetooth.managers.central.FPcmInitOptions;
import ru.flashpress.bluetooth.events.FPBluetoothEvent;
import ru.flashpress.bluetooth.constants.FPbtState;

var initOptions:FPcmInitOptions = new FPcmInitOptions(null, true);
var centralManager:FPCentralManager = new FPCentralManager(initOptions);
centralManager.addEventListener(FPBluetoothEvent.UPDATE_STATE, managerUpdateStateHandler);

function managerUpdateStateHandler(event:FPBluetoothEvent):void
{
    trace('managerUpdateStateHandler, state:', event.state);
	if (event.state == FPbtState.POWERED_ON) {
		startScan();
	}
}
```

#Start scan
```ActionScript
import ru.flashpress.bluetooth.managers.central.FPcmScanOptions;
import ru.flashpress.bluetooth.events.FPCentralManagerEvent;

function startScan():void
{
	trace('startScan');
	var options:FPcmScanOptions = new FPcmScanOptions(false, null);
	centralManager.startScan(options);
	centralManager.addEventListener(FPCentralManagerEvent.PERIPHERAL_DISCOVER, peripheralDiscoverHandler);
}

function peripheralDiscoverHandler(event:FPCentralManagerEvent):void
{
	trace('peripheralDiscoverHandler');
	trace('	name: '+event.peripheral.name);
	trace('	uuid: '+event.peripheral.uuid);
	trace('	id: '+event.peripheral.id);
	//
	connectToDevice(event.peripheral);
}
```



```ActionScript3
import ru.flashpress.bluetooth.managers.central.FPCentralManager;
import ru.flashpress.bluetooth.managers.central.FPcmInitOptions;
import ru.flashpress.bluetooth.data.FPBluetoothOptions;
import ru.flashpress.bluetooth.FPBluetooth;
import ru.flashpress.bluetooth.events.FPBluetoothEvent;
import ru.flashpress.bluetooth.events.FPCentralManagerEvent;
import ru.flashpress.bluetooth.constants.FPbtState;
import ru.flashpress.bluetooth.managers.central.FPcmScanOptions;
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheralConnectionOptions;
import ru.flashpress.bluetooth.events.FPPeripheralEvent;
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheral;
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheralConnectingState;
import ru.flashpress.bluetooth.helpers.service.FPService;
import ru.flashpress.bluetooth.helpers.service.FPServiceEvent;
import ru.flashpress.bluetooth.helpers.characteristic.FPCharacteristic;
import flash.events.MouseEvent;
import flash.desktop.Clipboard;
import flash.desktop.ClipboardFormats;

function log(...messages):void {
    var m:String = messages.join(' ');
    trace(m);
}
function logTitle(...messages):void {
	var m:String = messages.join(' ');
	log('<b><font color="#009900">['+m+']</font></b>');
}

var centralManager:FPCentralManager;
function initBluetooth():void
{
	FPBluetooth.demo(this.stage);
	//
	var options:FPBluetoothOptions = new FPBluetoothOptions();
	FPBluetooth.init(options);
    //
    logTitle('--- FPBluetooth ---');
    log('   version:', FPBluetooth.VERSION+'.'+FPBluetooth.BUILD);
    log('   available:', FPBluetooth.available);
    log('   platform:', FPBluetooth.platform);
    //
    var initOptions:FPcmInitOptions = new FPcmInitOptions(null, true);
	centralManager = new FPCentralManager(initOptions);
	centralManager.addEventListener(FPBluetoothEvent.UPDATE_STATE, managerUpdateStateHandler);
	centralManager.addEventListener(FPCentralManagerEvent.PERIPHERAL_DISCOVER, peripheralDiscoverHandler);
}
initBluetooth();

function managerUpdateStateHandler(event:FPBluetoothEvent):void
{
	logTitle('managerUpdateStateHandler');
	log('	state:', event.state);
	if (event.state == FPbtState.POWERED_ON) {
		startScan();
	}
}
function startScan():void
{
	var options:FPcmScanOptions = new FPcmScanOptions(true, null);
	centralManager.startScan(options);
}

function peripheralDiscoverHandler(event:FPCentralManagerEvent):void
{
	logTitle('peripheralDiscoverHandler');
	log('	device: '+event.peripheral);
	//
	connectToDevice(event.peripheral);
}

function connectToDevice(device:FPPeripheral):void
{
	logTitle('connectToDevice');
	log('	device:', device.id);
	var options:FPPeripheralConnectionOptions = new FPPeripheralConnectionOptions();
	options.notifyOnConnection = true;
	options.notifyOnDisconnection = true;
	options.notifyOnNotification = true;
	device.connect(options);
	//
	device.addEventListener(FPPeripheralEvent.UPDATE_CONNECTING_STATE, updateConnectingStateHandler);
}
function updateConnectingStateHandler(event:FPPeripheralEvent):void
{
	var device:FPPeripheral = event.currentTarget as FPPeripheral;
	logTitle('updateConnectingStateHandler');
	log('	device:', device.id);
	log('	connectingState:', device.connectingState);
	switch (device.connectingState) {
		case FPPeripheralConnectingState.CONNECTED:
			discoverServices(device);
			break;
	}
}

function discoverServices(device:FPPeripheral):void
{
	logTitle('discoverServices');
	log('	device:', device.id);
	device.discoverServiceUUIDs();
	device.addEventListener(FPPeripheralEvent.DISCOVER_SERVICES, discoverServicesHandler);
}

function discoverServicesHandler(event:FPPeripheralEvent):void
{
	logTitle('discoverServicesHandler');
	//
	var device:FPPeripheral = event.currentTarget as FPPeripheral;
	log('	device:', device.id);
	//
	var list:Vector.<FPService> = device.services.list;
	log('	services list:', list);
	//
	var i:int;
	var service:FPService;
	for (i=0; i<list.length; i++) {
		service = list[i];
		discoverCharacteristicFromService(service);
	}
}

function discoverCharacteristicFromService(service:FPService):void
{
	logTitle('discoverCharacteristicFromService');
	log('	service:', service.id);
	service.discoverCharacteristicUUIDs();
	service.addEventListener(FPServiceEvent.DISCOVER_CHARACTERISTICS, discoverCharacteristicsHandler);
}

function discoverCharacteristicsHandler(event:FPServiceEvent):void
{
	logTitle('discoverCharacteristicsHandler');
	//
	var service:FPService = event.currentTarget as FPService;
	log('	service:', service.id);
	//
	var list:Vector.<FPCharacteristic> = service.characteristics.list;
	log('	characteristics list:', list);
}
```