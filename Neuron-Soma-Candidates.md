The neuron soma candidates file allows bulk import of candidates for a specimen.

It is a CSV file with five expected columns.

The first line is expected to be a header line with the following columns

`xyz_raw,Brightness,Volume (µm³),Radii (μm),xyz_ccf_auto`

Each data line has the format

`"(21102.576, 3943.456, 8736.0)",793,92213,"(20.42, 24.68, 43.68)","(5900.0, 6450.0, 3725.0)"`

The xyz and radii columns must follow the parentheses and comma-separated format above.