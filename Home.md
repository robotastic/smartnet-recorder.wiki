# Items for Future Versions

The current version of the software is designed for Motorola SmartNet II trunked systems with all of the audio from the talkgroups encoded using the P25 CAI phase I protocol. This works great of the older DC Fire Department system, but the overall design is not that configurable.

The goal is to have a future version of the software that is more configurable and can handle more types of systems. The target would be to increase the type of trunking control channel that can be decoded to include P25. The type of audio channels that could be decoded would also include analog and P25 Phase II.  

Here are some planned items to get there:
* Create a config file to better describe both the trunked system which would be monitored and how the SDR(s) are configured to monitor it.
  * Right now, the systems is only designed for using a single SDR. For some systems it maybe necessary to use multiple SDRs to cover an entire system. T
