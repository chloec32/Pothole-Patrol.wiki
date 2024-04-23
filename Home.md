Welcome to the Pothole-Patrol wiki!

***


- potholeReport ( 
  INT(10) **ReportID** NOT NULL PRIMARY KEY,    // Auto-assign count
  STR(10) StreetLoc NOT NULL,                   // Middle, Left Right, Curb, Turnlane
  STR(10) Address NOT NULL,                     // Street Location
  STR(10) RepType NOT NULL,                     // Asphalt, Concrete, unknown
  INT(1)  Size NOT NULL                         //  Number 1-10
)

- workOrder ( 
  INT(10) **ReportID** FOREIGN KEY REFERENCES potholeReport(ReportID), 
  INT(10) RepPriority,                     //Auto-assigned by system
  INT(10) EstRepairTime,                   // Person-hours to repair
  STR(10) RepairStatus,                    // Default = Not Started, In-Progress, Fixed
  STR(10) StreetLoc REFERENCES potholeReport(StreetLoc)  // Middle, L, R, Curb ,Turnlane
  STR(10) Address REFERENCES potholeReport(Address),     // Street Location
  STR(10) RepType REFERENCES potholeReport(RepType),     // Asphalt, Concrete, unknown
  INT(1)  Size REFERENCES potholeReport(Size)            //  Number 1-10 
)

- 
