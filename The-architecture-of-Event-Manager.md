### Introduction
The event manager is a light-weight and high efficiency module providing the asynchronous message delivery. The goal of this module is trying to decrease the module dependency between the module of the Aion blockchain kernel. Therefore, any module can register the events it want to receive and sent the events to notify the other module has subscribed the events.


### <b>Event Manager</b> <sup>[src](https://github.com/aionnetwork/aion/blob/master/modEvtMgr/src/org/aion/evtmgr/IEventMgr.java)</sup>
Before start to use the event manager, the kernel needs to register the predefined event callbacks to the event manager to enable the event dispatching abilities in the event manager. When the kernel generate a new event, the event can be added into the event manager by calling **newEvent** or **newEvents**.

#### <b>EventExecuteService</b><sup><[src](https://github.com/aionnetwork/aion/blob/master/modEvtMgrImpl/src/org/aion/evtmgr/impl/es/EventExecuteService.java)</sup>
To listening the events, you should use EventExecuteService to retrieve the events by setting the event filters. When the event happens, the Event dispatcher in the event manager will dispatch the events to EventExecuteService instances if the event filter has been setup. 

#### <b>Event</b> <sup>[src](https://github.com/aionnetwork/aion/blob/master/modEvtMgr/src/org/aion/evtmgr/IEvent.java)</sup> 
Aion blockchain kernel defines 5 event categories, and Each event defines it own event callback. For example, in **Block** category, There are 3 event callback in the category: **ONBLOCK0**, **ONTRACE0**, and **ONBEST0**. 

#### <b>Handler</b> <sup>[src](https://github.com/aionnetwork/aion/blob/master/modEvtMgrImpl/src/org/aion/evtmgr/impl/abs/AbstractHandler.java)</sup> 
The event handler is a dispatcher to dispatch the events belong to the same event category to pass events to the **EventExecuteService** through <b>EventCallback</b> <sup>[src](https://github.com/aionnetwork/aion/blob/master/modEvtMgrImpl/src/org/aion/evtmgr/impl/callback/EventCallback.java)</sup>
