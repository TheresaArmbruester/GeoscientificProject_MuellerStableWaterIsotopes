# Müller CFA Water Isotopes

## Measurement Routine
### Morning
1. **Muller Good Morning Checklist** (on Google Drive, Login: cicisolab, ingenO19)
2. **Switch to sample (port 5)**
3. Open log book (Google Sheet in Drive)
4. Stop Allan Variance logging
5. Start new logging file (`Miscellaneous`)


### CFA run
1. **Valco on Port 5?**
2. Start `CFA run` logging file
3. Enter Top Bag ID
4. Ice on melter: ✓ `CFA system active`
5. Ice off melter ⇒ wait until Picarro shows  stable baseline back on mQ level for a few minutes ⇒  ~~✓~~ `CFA system active`
6. wait 10 s efore stopping logging file

### Calibration over lunch
1. Start Calibration
    - start `SMOW calibration` logging
    - in Software ⇒ `Sequence Configuration`
    - `Port Sequence:` 2,3,4
    - `Switch Interval:` 20 Minutes
    - `Go!` and confirm
    ⇒ runs for 60 minutes
2. Calibration complete? ⇒ **Switch the valve back to sample (port 5)!**
4. see **CFA run**

### End of day
1. Switch valve to **port 1** (mQ)
2. Close CFA overflow line
3. Start `Allan Variance` logging overnight
4. Is the fan on?
5. Friday? ⇒    enough mQ for the weekend? Maybe change pump tubing?

<p style="line-height: 4;">´</p>

## "Maintenance"

### Logging
1. in software: `Select Log Folder`(should be ...cfa_qt/data by default)
2. `Start Logger`
3. Choose `Allan Variance, SMOW calibration, CFA run or Miscellaneous`

### Laptop and Software
1. Login Laptop: IngenO19
2. Open VS Code + Terminal in VS Code
3. `conda activate cfa_qt`
4. Navigate to `cfa_qt` (cd...)
5. Execute `python3 main.py` ⇒ Software opens
6. Connect Valco valve
    - Port: `/dev/ttyUSB1`
    - `Connect valve`
7. Connect Picarro
    - Port: `/dev/ttyUSB0`
    - ✓ `Enable Picarro`
    - `Connect Picarro`

### Refilling mQ Water
- **Filter should not fall dry** ⇒ fill up when water level reaches mark
- (change to valve that is not mQ)
- close valve on lid (metal bar in horizontal direction)
- unscrew line from lid and close it off
- don't take lid and filter off completely, just fill back up with lid half on

### Changing pump tubing
- 3 stop pump tubing (black)
- cut to two stops
- Stop pump (red button)
- take holder out ⇒ change tubing ⇒ put holder back in
- Start pump
- Observe Picarro Data Viewer




