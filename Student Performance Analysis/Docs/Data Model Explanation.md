# Data Model Explanation

The data model follows a star-schema inspired architecture with multiple fact tables connected to shared dimension tables.

Primary keys:
- Email (Student Identifier)
- Date
- Quarter Mapping

Fact tables:
- Marks (Academic performance metrics)
- Attendance (Presence/absence tracking)
- Awards
- Certificates

Dimension tables:
- Users
- DateTable
- Academic Quarter
- Assessment Quarter Map

The model supports:
- Context transition calculations
- Ranking logic
- Percentile computation
- Comparative benchmarking