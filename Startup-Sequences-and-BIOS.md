# Startup sequences and BIOS

Acronyms and acronyms, welcome to another discussion of computers and their components.  The BIOS (basic input output system) and CMOS (complementary metal oxide semiconductor) are some of the most basic parts of a computer.

The BIOS is a utility program tasked with loading the operating system when the computer is turned on.  The CMOS is a battery powered random access memory (RAM) that contains specific settings and data required for the start-up of the operating system.

The operating system (OS) controls the computer, but cannot do so until the software is loaded into RAM which is volatile and loses all stored information when the power is turned off.  The central processing unit (CPU) is charged with finding and loading the OS when power is supplied to the computer and that is where the BIOS comes in.

As stated previously, the BIOS is a system utility program that performs a power on self test (POST) to determine if the hardware is functioning correctly, then initializes the hardware to enable the boot process.  While the CMOS is a battery powered RAM chip, the BIOS is a read only memory (ROM) chip.  This read only function protects the chip from malware infections and any other changes that will corrupt the component.  The chip contains firmware, which is embedded software.  When the CPU is turned on, it tasks the BIOS to locate the OS on the system, be it a hard drive, CD/DVD drive, or USB drive, and load the software into the system’s RAM.  In addition to locating the OS, the BIOS accesses the CMOS for current date, time, and user settings.  The BIOS also supplies a basic set of drivers for the OS.  Once the OS has be fully loaded into the computer’s main RAM, and is functioning, the BIOS passes control to the OS and is done until the next boot up.

During boot up, the BIOS performs the important task of the power on self test (POST).  These tests determine if the computer’s power supply is functioning correctly and that the CPU has a good connection with the PSU.  Additionally, the POST accesses the system’s RAM, hard drive, cooling fan, mouse, and keyboard.  Once all these checks have cleared, the BIOS initiates the bootstrap program to load the OS into the computer’s main RAM.  If any of these checks fails, the system will beep and display an error message on the monitor noting which area needs attention. After the OS has successfully been loaded into the RAM and is functioning correctly, the BIOS hands over control to the OS.

The CMOS uses a lithium battery to ensure the RAM maintains a real time clock with the current date and time.  Additionally, the CMOS stores user settings and possibly a password enabling the boot sequence to start.  The lithium battery, similar to ones you find in watches, typically lasts for 5 years.  At that time, any failure of the power supply to the CMOS RAM can affect the computer boot up in various ways.  

A loss of power to the battery could cause the system to display the incorrect date and time each time it is turned on.  Additionally, because the CMOS contains the boot order, any failure will result in the BIOS being unable to determine where to search for the OS and it will fail to boot.  Finally, if the BIOS is unable to load the appropriate drivers for the initial start up of the OS, some peripherals and hardware may be affected as well.

As you can see, computer components work together either in support or complementary roles.  Without a good battery in the CMOS, the BIOS will have issues loading the OS.  Without the BIOS performing the POST, leading the necessary drivers, locating the OS, and ensuring it is operational before handing over control, the computer would never get to the user interface you require to perform anything but the simplest task.  The CMOS and BIOS are important parts of the computer start up process.

Associated readings and videos:

BIOS and CMOS:
https://www.learncomputerscienceonline.com/bios/

The startup sequence of a computer:
https://www.futurelearn.com/courses/computer-systems/0/steps/53497

What happens when we turn on computer: https://www.geeksforgeeks.org/what-happens-when-we-turn-on-computer/

Prowler boot sector virus: 
https://www.youtube.com/watch?v=fSL4J0zhMcY

