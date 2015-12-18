1. [Init FPBluetooth library](#init)
2. [Create CentralManager](#create-centralmanager)
2. [Start scan](#start-scan)
2. [Connect to device](#connect-to-device)
2. [Discover services](#discover-services)
2. [Discover characteristic](#discover-characteristic)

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

# Connect to device
```ActionScript
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheralConnectionOptions;
import ru.flashpress.bluetooth.events.FPPeripheralEvent;
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheralConnectingState;
import ru.flashpress.bluetooth.helpers.peripheral.FPPeripheral;

function connectToDevice(device:FPPeripheral):void
{
	trace('connectToDevice:', device.id);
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
	trace('updateConnectingStateHandler');
	trace('	device:', device.id);
	trace('	connectingState:', device.connectingState);
	switch (device.connectingState) {
		case FPPeripheralConnectingState.CONNECTED:
			discoverServices(device);
			break;
	}
}
```

#Discover services
```ActionScript
import ru.flashpress.bluetooth.helpers.service.FPService;

function discoverServices(device:FPPeripheral):void
{
    trace('discoverServices');
    trace('   device:', device.id);
    device.discoverServiceUUIDs();
    device.addEventListener(FPPeripheralEvent.DISCOVER_SERVICES, discoverServicesHandler);
}

function discoverServicesHandler(event:FPPeripheralEvent):void
{
    trace('discoverServicesHandler');
    //
    var device:FPPeripheral = event.currentTarget as FPPeripheral;
    trace('   device:', device.id);
    //
    var list:Vector.<FPService> = device.services.list;
    trace('   services list:', list);
    //
    var i:int;
    var service:FPService;
    for (i=0; i<list.length; i++) {
        service = list[i];
        discoverCharacteristicFromService(service);
    }
}
```

#Discover characteristic
```ActionScript
import ru.flashpress.bluetooth.helpers.service.FPServiceEvent;
import ru.flashpress.bluetooth.helpers.characteristic.FPCharacteristic;

function discoverCharacteristicFromService(service:FPService):void
{
    trace('discoverCharacteristicFromService');
    trace('   service:', service);
	trace('   id:', service.id);
	trace('   uuid:', service.uuid);
	trace('   uuid description:', service.uuidDescription);
    service.discoverCharacteristicUUIDs();
    service.addEventListener(FPServiceEvent.DISCOVER_CHARACTERISTICS, discoverCharacteristicsHandler);
}

function discoverCharacteristicsHandler(event:FPServiceEvent):void
{
    trace('discoverCharacteristicsHandler');
    //
    var service:FPService = event.currentTarget as FPService;
    trace('   service:', service.id);
    //
    var list:Vector.<FPCharacteristic> = service.characteristics.list;
    trace('   characteristics list:', list);
}
```

