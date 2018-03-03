# libsumo.net Wiki
## How to use library

### Prerequisite:
- Jumping Drone
- Computer on Windows
- Wireless 

### Basic usage (Console Application): 

	SumoController ctrl = new SumoController();
	if (ctrl.Connect())
	{
		// Make a square
		for (int i = 0; i < 4; i++)
		{
			run = true;
			
			// forward about 1m
			Task.Run(() => { while (run) ctrl.Move(40, 0); } );
			Thread.Sleep(1500);
			
			//Stop
			run = false;
			
			// Turn 90°
			ctrl.QuickTurn((float)Math.PI / 2);
		}                                
	}
	
	ctrl.Disconnect();
	ctrl.Dispose();

### Moving
SumoController offer basic move of jumping drone:

`Move(sbyte speed, sbyte turn)` to forward and turn
`QuickTurn(float Angle)` to quick turn of a Radian Angle

But it's can control Posture, Animation and Jump:

`Postures(SumoEnum.Posture Posture)`

`Animation(SumoEnum.Animation Animation)`

`Jump(SumoEnum.Jump JumpType)`

About Jump, Jumping drone can kick in object. For that, Use `Posture.Kicker` and call `JumpLoad()` to compress Spring
to release Spring and _kick_ call `Jump(SumoEnum.Jump.LongJump)`

### Using Events
#### Video
SumoController have many events that drone sent.
Video has proper event `ctrl.ImageAvailable` wich offer:
`LibSumo.Net.Events.ImageEventArgs` that contains `RawImage` in OpenCV Mat format.
you can easily use `.ToWriteableBitmap(PixelFormats.Bgr24);` to be used in Image component

#### Other Event
All other events are sent in `ctrl.SumoEvents += Ctrl_SumoEvents;`
You can easily _switch()_ on `SumoEventArgs.TypeOfEvent` to get what event is sent.

	switch(e.TypeOfEvent)
	{
		case (SumoEnum.TypeOfEvents.BatteryAlertEvent):
			break;
		case (SumoEnum.TypeOfEvents.BatteryLevelEvent):		
			break;
		case (SumoEnum.TypeOfEvents.Connected):		
			break;
		case (SumoEnum.TypeOfEvents.Disconnected):
			break;
		case (SumoEnum.TypeOfEvents.Discovered):		
			break;
		case (SumoEnum.TypeOfEvents.PilotingEvent):
			break;
		case (SumoEnum.TypeOfEvents.PostureEvent):		
			break;
		case (SumoEnum.TypeOfEvents.RSSI):		
			break;
	}

Then use properties of `SumoEventArgs` to get correct value

	public SumoEnum.Posture Posture { get; set; }
	public SumoEnum.BatteryAlert BatteryAlert { get; set; }
	public int BatteryLevel { get; set; }
	public int Rssi { get; set; }	
	public sbyte Speed { get; set; }
	public sbyte Turn { get; set; }


### Using Piloting Class: 

