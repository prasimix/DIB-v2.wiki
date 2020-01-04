We tested possibilities and find out that we can transfer 1920X1080@30Hz picture.

For test we have used two ULX3S boards, one is generating picture, second has PMOD shield on bidirectional differential pins and will forward picture to onboard HDMI connector.

On board and PMOD we are using 4 differential lines, one is for clock and remaining lines are for RGB colors.

At first we had problems with received data we got garbage on screen, data was arriving but it was broken.

Problem was that differential lines did not have termination resistor.

If LVDS standard is used resistor can be added by adding DIFFRESISTOR=100 to lpf file.

That will enable internal resistor between positive and negative differential line.

After adding resistor we got picture without errors on receiving board.

As LVDS does not offer Bi-directional we tried LVCMOD25D standard, but problem was that with this standard internal DIFFRESISTOR cannot be used.

To fix that we added external 200ohm resistor between each line we use.

After adding resistor and got picture without error.

We still do not have sample for testing bidirectional communication,but it seams best to use LVCMOD25D standard so we can try bidirectional if we need it in feature...

When designing new board we need to be careful because some banks are not true differential and they do not offer input.

Best way would be to use complete bank for data transfer between modules.

![LVDS IN>OUT](https://pbs.twimg.com/media/ENJYPHUXUAA7l7q?format=jpg&name=small)

Sample code:

[GPDI_mirror](https://github.com/goran-mahovlic/GPDI_mirror)

Documents:
Page 11 table 3.2. Differential I/O Standards

[CrossLinksysIOUsageGuide](http://www.latticesemi.com/-/media/LatticeSemi/Documents/ApplicationNotes/AD/CrossLinksysIOUsageGuide.ashx?document_id=51657)

[FPGA-TN-02032-1-2-ECP5-ECP5G-sysIO-Usage-Guide](http://www.latticesemi.com/-/media/LatticeSemi/Documents/ApplicationNotes/EH/FPGA-TN-02032-1-2-ECP5-ECP5G-sysIO-Usage-Guide.ashx?document_id=50464)

[sysIOUsageGuidelinesforLatticeDevices](http://www.latticesemi.com/~/media/LatticeSemi/Documents/ApplicationNotes/PT/sysIOUsageGuidelinesforLatticeDevices.PDF?document_id=3469)