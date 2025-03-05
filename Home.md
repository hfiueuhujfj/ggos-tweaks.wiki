Tweaks taken from official GGOS Github

# Main Tweaks

## Printing

Enables / Disables Printing functionality.
Enabling feature will then require driver installation.

## Lanman Workstation

Enables / Disables network sharing capabilities.

Lanman Workstation is a service that allows the computer to connect with other network resources such as shared files or printers available on a specific network. The Lanman Workstation service is essential for enabling network communicatons and resource sharing in Windows environments, playing a critical role in the system's networking capabilities.

## Bluetooth

Enables / Disables Bluetooth functionality.

Wireless mice / keyboards / controllers require this to be enabled.

## Notifications

Enables / Disables Notifications.

## VPN and PPPoE Connections

Enables / Disables VPN and PPPoE connection capabilities on Windows.

VPNs may still not work, try using OpenVPN protocol rather than Wireguard.

PPPoE (Point-to-Point Protocol over Ethernet) is a network protocol that combines Point-to-Point Protocol (PPP) with Ethernet protocol which is the standard for local area networks (LAN). This combination allows multiple users in a LAN to connect to the internet through a shared modem or router, while maintaining individual connections with unique authentication credentials.

## Wifi

Enables / Disables Wifi functionality.

Does not impact ethernet connections.

## Gamebar

Enables / Disables Xbox Gamebar on Windows.

## User Account Control (UAC)

Enables / Disables User Account Control.

Disabling UAC will cause every program to always run as ADMINISTRATOR without prompting the user.

UAC is enabled by default on Windows, enabling this will prompt the user when running programs as ADMINISTRATOR.

## Enable / Disable All

Enables / Disables all tweaks in this section. 

Does not include GGOS defaults.

## GGOS Defaults

Applies GGOS default tweaks including GGOS default theme.

# Optional Tweaks

## Boot Menu Policy

Applies Standard / Legacy Boot Menu Policies.

Boot menu policy is what determines the style of boot menu presented during system startup.

The standard boot menu policy is the default system startup style for Windows version 8, 10, and 11. It features a graphical interface with mouse and touch support, providing a more user friendly experience.
The legacy boot menu policy is the default system startup style for Windows 7. It reverts the boot menu to the classic text-based interface found in earlier versions of Windows.

## Synthetic Timers 

Enables Synthetic Timers and Disables UsePlatformTick.

Disables Synthetic Timers and Enables UsePlatformTick.

UsePlatformTick determines whether the system uses the platform's hardware timer as the basis for its system timer, disabling Synthetic Timers. Adjusting this setting can influence system performance and input responsiveness. For instance, enabling useplatformtick (Disabling Synthetic Timers) forces the system to rely on the platform clock, which can lead to more accurate timing resolution and potentially enhance input responsiveness. 

Synthetic Timers are specialised mechanisms that allow the system to schedule tasks to occur at specific times in the future. They can be configured as either one-time (one-shot) or recurring (periodic) timers. When a synthetic timer reaches its set time, it sends a signal to trigger the appropriate task or interrupt.  These timers are managed by the hypervisor, a layer of software that controls virtual machines and ensures that timer signals are delivered accurately, but not before their scheduled times. This precision is crucial for maintaining the correct timing of various system operations and applications.

## TscSyncPolicy

Applies Default / Legacy / Enhanced TscSyncPolicy.

The Time Stamp Counter (TSC) is a processor register that counts the number of cycles since the last reset, providing a high-resolution timing mechanism. The TscSyncPolicy setting in Windows controls how the system synchronises this counter across multiple CPU cores, ensuring consistent timing information.
Modifying the TscSyncPolicy can influence system performance and input responsiveness. For example, setting it to 'enhanced' may improve coordination between CPU cores, potentially enhancing performance in multi-threaded applications. Conversely, the 'legacy' setting might benefit scenarios requiring minimal input latency. However, these effects can vary depending on specific hardware configurations and workloads.

## GPU Preemption

Enables / Disables GPU Preemption.

GPU preemption refers to the ability of a graphics processing unit (GPU) to interrupt its current tasks to prioritize more urgent ones. This mechanism is crucial for maintaining system responsiveness, especially when multiple applications or processes compete for GPU resources.
Enabling GPU preemption allows high-priority tasks, such as rendering user interfaces or processing real-time data, to be serviced promptly. This reduces latency and enhances the user experience by preventing less critical tasks from causing delays.
However, it may introduce some performance overhead due to the need for context switching. The overall impact on performance depends on the specific hardware, software, and workload characteristics.

## Large System Cache

Enables / Disables Large System Cache.

The Large System Cache setting determines the size of the file system cache that the system maintains in memory. This cache temporarily stores frequently accessed data from the disk, allowing for quicker retrieval and improved performance.
On servers, enabling a large system cache can enhance performance by allowing more data to be cached, reducing disk I/O operations. However, on desktop systems, this setting might lead to reduced performance for applications, as it decreases the memory available for them.
For Servers: Enabling a large system cache can be beneficial, especially if the server primarily handles file-sharing tasks.
For Desktops: It's generally advisable to keep the default setting to ensure applications have sufficient memory.

## MMCSS

Enables / Disables MMCSS.

The Multimedia Class Scheduler Service (MMCSS) is a Windows service designed to enhance the performance of multimedia applications by prioritizing their access to CPU resources. This ensures that time-sensitive tasks, such as audio and video playback, receive the necessary processing power without being disrupted by other system activities.

### Enabling MMCSS:

Enhances performance for multimedia applications by allocating them higher CPU priority, leading to smoother audio and video processing.
Allows multimedia tasks to utilize more CPU resources without significantly affecting lower-priority applications. 
Could affect network performance when multimedia applications are active, as MMCSS may throttle network traffic to prioritize media processing. 

### Disabling MMCSS:

Might reduce system stuttering or responsiveness issues observed during multimedia processing. 
Could alleviate network performance concerns when running multimedia applications. 
May lead to degraded performance in multimedia applications due to lack of CPU priority management.
Could result in increased CPU usage by multimedia tasks, potentially affecting the responsiveness of other applications.

## Network Autotuning

Enables / Disables Network Autotuning.

Network Auto-Tuning is a feature in Windows operating systems that dynamically adjusts the size of the TCP (Transmission Control Protocol) receive window to optimise network performance. It aims to enhance data transfer speeds over various network connections by adapting to changing network conditions.

By optimizing the receive window size based on real-time network conditions, Auto-Tuning can enhance data transfer rates, especially over high-latency or high-bandwidth networks.
The feature adjusts to varying network environments, ensuring efficient data flow without manual configuration.
Some older network devices, such as routers and firewalls, may not support Auto-Tuning. Incompatibility can lead to slow data transfers or connectivity problems. 

Network Performance: While Auto-Tuning generally improves performance, certain network configurations or specific applications might experience issues. In such cases, adjusting or disabling Auto-Tuning could be beneficial.

## Power Throttling

Enables / Disables Power Throttling.

Power Throttling is a Windows feature designed to optimize battery life on portable devices by managing the CPU's power consumption. It dynamically adjusts the CPU's performance based on the demands of active applications, reducing power usage during periods of low activity.

Power Throttling should ONLY be enabled on LAPTOPS.
Should be disabled on Desktops.

## Taskbar Previews

Enables / Disables Taskbar Previews

Taskbar previews, also known as thumbnail previews, are a feature in Windows operating systems that provide a quick visual glimpse of open application windows when you hover your mouse pointer over their respective icons on the taskbar. This functionality allows users to swiftly switch between applications and monitor content without fully maximizing windows.

## Remove Powerplans from Context Menu

Removes "Choose a Power Plan" option from the context menu when right clicking the desktop.

## Remove Run with Priority from Context Menu

Removes "Run with Priority" option from the context menu when right clicking a .exe file.

## Restore Default Alt-Tab Behaviour

Restores the default Windows 10 alt-tab behaviour which shows the thumbnail of the app, rather than just the icon.

## Restore Default GGOS Theme

Restores the default look of GGOS when first installing it. This modifies context menus, file explorer, and other features.









