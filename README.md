``` csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class Student
{
    public int CompletedLabsCount { get; set; }
}

public class ExamEligibilityService
{
    private const int AbsentMark = 0;
    private const double MaxAllowedAbsenceRate = 0.25;
    private const int MinRequiredLabsCount = 5;

    public bool IsEligibleForExam(Student student, IReadOnlyList<int> attendanceRecords)
    {
        if (student == null) throw new ArgumentNullException(nameof(student));
        if (attendanceRecords == null) throw new ArgumentNullException(nameof(attendanceRecords));

        return HasAcceptableAttendance(attendanceRecords)
            && HasCompletedRequiredLabs(student);
    }

    private bool HasAcceptableAttendance(IReadOnlyList<int> attendanceRecords)
    {
        int absencesCount = CountAbsences(attendanceRecords);
        double maxAllowedAbsences = attendanceRecords.Count * MaxAllowedAbsenceRate;
        return absencesCount <= maxAllowedAbsences;
    }

    private int CountAbsences(IReadOnlyList<int> attendanceRecords)
    {
        return attendanceRecords.Count(record => record == AbsentMark);
    }

    private bool HasCompletedRequiredLabs(Student student)
    {
        return student.CompletedLabsCount >= MinRequiredLabsCount;
    }
}
