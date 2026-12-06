# Attendance Database Design

## Table 1: AttendanceSession

Purpose: Stores each attendance session conducted by staff.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| date | DateField | |
| subject | ForeignKey | Subject ID |
| staff | ForeignKey | Staff ID |
| class_name | CharField | |
| period | IntegerField | |

## Table 2: AttendanceRecord

Purpose: Stores individual student attendance.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| session | ForeignKey | AttendanceSession ID |
| student | ForeignKey | Student ID |
| status | CharField | |
| marked_at | DateTimeField | |
| remarks | TextField | |

Rules:
1. A student cannot have duplicate attendance in the same session.
2. Status can be Present or Absent.
3. Only enrolled students can have attendance records.

## Table 3: AttendanceCorrection

Purpose: Stores requests and details of attendance corrections.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| attendance_record | ForeignKey | AttendanceRecord ID |
| requested_by | ForeignKey | Staff ID |
| old_status | CharField | |
| new_status | CharField | |
| reason | TextField | |
| requested_at | DateTimeField | |
| approved_by | ForeignKey | Management ID |
| approval_status | CharField | |

## Table 4: InternalMarkRule

Purpose: Stores rules for calculating internal marks.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| rule_name | CharField | |
| maximum_marks | DecimalField | |
| attendance_weightage | DecimalField | |
| minimum_attendance | DecimalField | |
| is_active | BooleanField | |

## Table 5: InternalMark

Purpose: Stores student internal examination marks.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| student | ForeignKey | Student ID |
| subject | ForeignKey | Subject ID |
| staff | ForeignKey | Staff ID |
| assessment_name | CharField | |
| marks_obtained | DecimalField | |
| maximum_marks | DecimalField | |
| remarks | TextField | |
| created_at | DateTimeField | |

## Table 6: AuditLog

Purpose: Records important changes made in the attendance and marks modules.

| Field Name | Data Type | Key |
|---|---|---|
| id | AutoField | Primary Key |
| user | ForeignKey | CustomUser ID |
| action | CharField | |
| module | CharField | |
| description | TextField | |
| created_at | DateTimeField | |

# Database Relationships

1. AttendanceSession has multiple AttendanceRecords.
2. Each AttendanceRecord belongs to one Student.
3. Each AttendanceRecord belongs to one AttendanceSession.
4. AttendanceCorrection belongs to one AttendanceRecord.
5. InternalMarkRule defines the calculation rules.
6. InternalMark belongs to one Student.
7. InternalMark belongs to one Subject.
8. InternalMark is entered by one Staff member.
9. AuditLog records actions performed by users.

# Database Constraints and Validation Rules

## Attendance Rules

1. A student cannot have duplicate attendance in the same session.
2. Only enrolled students can have attendance records.
3. Attendance status must be Present or Absent.
4. Only authorized staff can mark attendance.
5. Closed attendance sessions cannot be modified without permission.

## Attendance Correction Rules

1. Every correction must have a valid reason.
2. Previous attendance status must be stored.
3. Only authorized management users can approve corrections.

## Internal Marks Rules

1. Marks cannot be negative.
2. Obtained marks cannot exceed maximum marks.
3. Only assigned staff can enter marks.
4. Internal marks must follow approved calculation rules.

## Audit Rules

1. Important attendance and marks changes must be recorded.
2. Each audit record must identify the user who performed the action.


