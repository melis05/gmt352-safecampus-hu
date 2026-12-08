# SafeCampus-HU
### A time- and capacity-aware earthquake evacuation and check-in system for Hacettepe University Beytepe Campus

**Course:** GMT 352 – Geographical Information Systems, Final Project (Dr. Berk Anbaroğlu)
**Department:** Harita Mühendisliği / Geomatics Engineering, Hacettepe University
**Author(s):** Melis Nimet Kazan
**Status:** Week 1 – SDG investigation, problem definition, legal/ethical aspects, Requirements I

---

## 1. Project schedule and repository layout

| Week | Deadline | Deliverable | Status |
|---|---|---|---|
| W1 | 8 Dec | Repo active, UN SDGs investigated, problem definition + legal/ethical aspects, Requirements I | ✅ this README |
| W2 | 15 Dec | Requirements II (actors ↔ use cases), ER diagram (≥ 5 entities), 3 UML diagrams | ⏳ |
| W3 | 22 Dec | Database realisation (≥ 200 rows per table), ≥ 5 queries | ⏳ |
| F | 27 Dec 23:59 | Final report (max. 10 pages) uploaded to HADI | ⏳ |

```
/docs        requirements, notes, literature (Scopus paper summary)
/diagrams    ER, class, use-case, state-machine, sequence diagrams
/sql         schema.sql, sample_data.sql, queries.sql
/data        real-life datasets (OSM extract, hazard data) + source & licence notes
/report      final report (PDF)
```

---

## 2. Investigation of the UN Sustainable Development Goals

The 17 SDGs were reviewed for goals that a campus-scale geospatial system can support. Disaster preparedness on a university campus touches three goals:

| SDG | Target / indicator | Relevance to this project |
|---|---|---|
| **SDG 11 – Sustainable cities and communities** (primary) | **Target 11.5:** reduce deaths and people affected by disasters. **Indicator 11.5.1:** deaths, missing persons and directly affected persons per 100,000 population. **Indicator 11.b.2:** local governments that adopt and implement local disaster risk reduction strategies | The system reduces the time needed to find *missing* persons after an earthquake. It also produces measurable preparedness data: drill evacuation times, check-in rates and overloaded assembly areas. A university is a "small city" of tens of thousands of people, so its emergency plan works as a local DRR strategy. |
| **SDG 4 – Quality education** | **Target 4.a:** education facilities that are disability-sensitive and provide safe, inclusive learning environments. **Indicator 4.a.1(d):** schools with adapted infrastructure for students with disabilities | The database records accessible exits, ramps and elevators, and computes step-free routes to assembly areas. This shows which buildings are *not* safely accessible during an evacuation. |
| SDG 13 – Climate action | Target 13.1: resilience and adaptive capacity to hazards and natural disasters | Preparedness and regular drills increase resilience. The UN reports safe evacuation of persons with disabilities as a progress area under 13.1. |

**How the system contributes to measuring the indicators:**
1. **Missing / affected persons (11.5.1):** After an event, the system lists in real time who was expected in each building but has not checked in at an assembly area. This shortens search-and-rescue time, and the event record stores the final counts of safe, injured and missing people.
2. **Preparedness (11.b.2, 13.1):** Each drill is stored with its evacuation time, check-in rate and the assembly areas that exceeded capacity. These are measurable indicators of the campus DRR strategy.
3. **Accessibility (4.a.1(d)):** The share of buildings with a step-free route to an assembly area can be reported per faculty.

---

## 3. Problem definition

Türkiye is a high-seismic-risk country, and the February 2023 earthquakes showed how important the first hours after an event are. Beytepe Campus is a large suburban campus with tens of thousands of students and staff. Its population changes strongly during the day: a faculty building can be nearly empty at 08:00 and full at 10:30.

Current emergency plans are **static**:
- Each building is assigned an assembly area, but nobody checks whether that area can hold everyone who might arrive at a particular hour.
- After an evacuation there is no fast way to know **who is safe and who is missing**. Wardens rely on paper lists or headcounts.
- People with disabilities are not systematically included. The plans do not record whether a step-free route to the assembly area exists.
- If a building or path is damaged, the plan has no way to redirect people to a secondary assembly area.

**Problem statement:** *Beytepe Campus has no integrated geospatial database that links buildings, time-dependent occupancy, assembly areas, accessible routes and post-event check-ins. Emergency teams therefore cannot quickly tell whether assembly areas will overflow, which routes are usable, and who is still missing after an earthquake.*

**Aim:** Design a spatial database (PostgreSQL + PostGIS) and its processes to
(a) estimate building occupancy by time from the course schedule,
(b) check assembly-area capacity for any day and time,
(c) provide accessible walking routes, and
(d) manage post-event check-in and missing-person lists.
The system is a **smart-campus / smart-city** process.

**Scope (mini-world boundary):** Academic, dormitory and service buildings of Beytepe Campus mapped in OpenStreetMap, their designated assembly areas, and the campus pedestrian network. Hazard type: earthquake. Fire and other emergencies are out of scope but could be added later.

---

## 4. Legal aspects

| Topic | Regulation | Implication for the design |
|---|---|---|
| Emergency plans in workplaces | **Law No. 6331** on Occupational Health and Safety and the **İşyerlerinde Acil Durumlar Hakkında Yönetmelik** (RG 18.06.2013, No. 28681; amended RG 01.10.2021, No. 31615) | A university is a workplace under Law 6331. The regulation defines an *assembly point (toplanma yeri)* as a safe place at a distance where people will not be affected by the emergency. It requires an evacuation plan showing escape routes and assembly points, at least one drill per year, and measures to **accompany elderly, disabled and pregnant people** during evacuation ([regulation](https://www.turmob.org.tr/arsiv/mbs/resmigazete/28681-18.06.2013_28681-1.pdf)). → The system stores assembly points, escape routes, drills and an assistance-needs register. |
| University regulation | **Hacettepe University OHS Directive** (2025) | Defines the university's emergency plans and the OHS coordination unit ([directive](https://www.hacettepe.edu.tr/duyuru/yonergeler/HU_ISGYonerge240225.pdf)). → The OHS coordinator is the main system owner (actor). |
| Fire safety of buildings | **Binaların Yangından Korunması Hakkında Yönetmelik** (2007) | Must be considered when evacuation methods are designed. → Building exits and escape stairs are stored as attributes. |
| Building seismic safety | **Türkiye Bina Deprem Yönetmeliği** (2018) | → Building attributes include construction year and structural system, and post-event inspection status (safe / damaged / no entry). |
| Accessibility | **Law No. 5378** on Persons with Disabilities | Public buildings must be accessible. → Ramps, elevators and accessible exits are stored, and step-free routes are computed. |
| Personal data | **KVKK – Law No. 6698**, amended by Law No. 7499 (2024) | Check-ins link a person's identity to a location and time. Disability or health information is **special-category personal data** (Art. 6) and needs explicit consent ([KVKK](https://www.kvkk.gov.tr/Icerik/6875/2020-93)) or another legal basis listed in Art. 6, such as protecting life when consent is physically impossible. → The assistance-needs register is **voluntary**, separately consented and access-restricted, and stores only the type of help needed (e.g. "wheelchair user"), not a diagnosis. |
| Geospatial data | **Law No. 7221** on GIS; OpenStreetMap **ODbL** licence | Building and path geometry come from OSM (attribution required). If campus data from the university are used, they are used internally and not republished. |

## 5. Ethical aspects

- **No surveillance / no function creep:** The system does **not** track people continuously. A location is recorded only when a person actively checks in at an assembly area during an evacuation event or drill. Check-in data must **never** be used for class attendance, discipline or performance evaluation.
- **Dignity and inclusion:** People who need assistance register voluntarily and decide what is stored. Assistance is organised through a "buddy"/warden, not by publicly labelling people.
- **Data minimisation and retention:** Drill check-ins are anonymised after the drill report is produced. Real-event check-in data are kept only as long as the emergency response and legal reporting require.
- **Reliability and false sense of safety:** An earthquake can cut power and the internet. The system must have an offline fallback: printed building lists generated from the database and local caching of check-ins. A missing check-in must never be treated as proof that a person is safe *or* trapped. It only triggers a search.
- **Fairness:** Capacity checks and routes must work for everyone, including visitors, people who do not use smartphones, and people who do not speak Turkish. Check-in by warden on behalf of a person is therefore supported.
- **Transparency:** Assumptions such as occupancy estimates from the timetable and m² per person in assembly areas are documented, because emergency decisions depend on them.

---

## 6. Mini-world (first version)

> The campus consists of **buildings**. Each building has a footprint polygon, number of floors, construction year, structural system and accessibility attributes (ramp, elevator, accessible exit). Each building has one or more **exits** (points).
> Each building contains **rooms** (classrooms, labs, offices) with a capacity.
> **Course sessions** take place in rooms at a weekday and time slot with an expected number of students. From these sessions plus staff offices, the system estimates the **occupancy of each building for each time slot**.
> Each building is assigned a primary and a secondary **assembly area**. An assembly area is a polygon with a usable area and a capacity derived from a m²-per-person parameter.
> The campus **pedestrian network** consists of path segments with length, surface and a step-free flag. Exits and assembly areas are connected through this network.
> **Persons** (students, staff, visitors) are registered. A person may voluntarily register an **assistance need** and be linked to a **warden** or buddy.
> An **evacuation event** (a drill or a real earthquake) has a start time and states: *planned → active → accounting → closed*. During an event, persons **check in** at an assembly area (QR code, app or warden) with a status: safe / injured / needs help.
> After a real event, each building receives an **inspection status** (unknown → safe / damaged / no entry). If a building's primary assembly area or its route is unsafe, people are redirected to the secondary area.
> The system produces a **missing-persons list** per building and an **event report**: evacuation time, check-in rate and overloaded assembly areas.

**Candidate entities (refined in W2):** Building, Exit, Room, CourseSession, AssemblyArea, PathSegment, Person (→ Student / Staff / Visitor), AssistanceNeed, Warden, EvacuationEvent, CheckIn, BuildingInspection.

---

## 7. Actors and stakeholders

| Actor (direct user) | How the system serves them |
|---|---|
| **OHS coordinator / campus emergency manager** | Plans assembly areas, checks capacity by time, starts and closes events, reviews drill reports |
| **Building warden / emergency team member** | Sees their building's expected occupancy and assistance needs, checks people in, sees the missing list |
| **Student / staff member** | Sees their assigned assembly area and route, checks in as safe or needing help |
| **Person needing assistance** | Registers needs voluntarily, gets step-free routes, is linked to a warden |
| **Building inspector (Yapı İşleri / engineers)** | Records post-earthquake building status, which changes routing and assignments |
| **Search-and-rescue team (AFAD, fire brigade, campus security)** | Receives the missing-persons list per building with the last expected room |
| **System administrator** | Loads OSM data and timetables, manages users, roles and consents |

**Indirect stakeholders:** university management (Rektörlük), the KVKK data protection officer, families of students, the Disability Unit, and visitors to the campus.

---

## 8. Requirements – I

### 8.1 Functional requirements

| ID | Requirement | Main actor |
|---|---|---|
| FR-01 | Store buildings with footprint, floors, construction year, structural system and accessibility attributes. Store building exits as points. | Admin |
| FR-02 | Store rooms with building, floor and capacity. | Admin |
| FR-03 | Store the weekly course schedule (room, weekday, time slot, expected students) and estimate building occupancy per time slot. | System |
| FR-04 | Store assembly areas as polygons. Compute capacity as usable area ÷ m² per person (parameter). | OHS coordinator |
| FR-05 | Assign each building a primary and a secondary assembly area. | OHS coordinator |
| FR-06 | For any weekday and time, compute the expected load of each assembly area and flag areas whose capacity is exceeded. | OHS coordinator |
| FR-07 | Store the pedestrian network and compute walking distance from each exit to its assembly area, including a step-free-only option. | System |
| FR-08 | Let persons voluntarily register an assistance need with explicit consent and link them to a warden. | Person / warden |
| FR-09 | Create and manage evacuation events (drill / real) with the states planned → active → accounting → closed. | OHS coordinator |
| FR-10 | Record check-ins (person, assembly area, time, status) by QR code, app or warden. | Person / warden |
| FR-11 | Produce a missing-persons list per building: expected occupants without a check-in. | Warden / SAR team |
| FR-12 | Record post-event building inspection status. Redirect assignments to the secondary assembly area when the primary area or route is unsafe. | Inspector / system |
| FR-13 | Produce an event report: evacuation time, check-in rate, overloaded areas. | OHS coordinator |
| FR-14 | Provide role-based access (person, warden, coordinator, inspector, SAR, admin). | Admin |

### 8.2 Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Platform:** PostgreSQL with the PostGIS extension. Geometry is stored in a metric projected CRS for Ankara (TUREF / TM33, EPSG:5254) for distance and area calculations. |
| NFR-02 | **Privacy (KVKK):** identity, check-in and assistance-need data are stored in separate access-restricted tables. Consent records are kept, and drill data are anonymised after reporting. |
| NFR-03 | **Performance:** the missing-persons list for one building is returned in under 2 s during an event. |
| NFR-04 | **Availability:** the system offers an offline fallback (printable lists, locally cached check-ins that are synchronised later). |
| NFR-05 | **Usability:** check-in takes no more than 2 taps or 1 QR scan. The interface is available in Turkish and English. |
| NFR-06 | **Interoperability:** layers can be exported as GeoJSON and served via OGC services (WMS/WFS) to campus maps. |
| NFR-07 | **Auditability:** every check-in and status change is time-stamped with the user who made it. |
| NFR-08 | **Reproducibility:** schema, sample data and queries are version-controlled in this repository. |

### 8.3 Data requirements: real-life datasets planned

| Dataset | Use in the system | Access / licence |
|---|---|---|
| OpenStreetMap: buildings, footways, entrances on Beytepe Campus | Building, Exit and PathSegment entities | ODbL |
| Hacettepe "Accessible Campus" information (ramps, platforms, elevators) | Accessibility attributes of buildings | Public web page |
| Beytepe Campus imar plan reports (Ministry of Environment, 2025) | Land use, open areas for candidate assembly areas | Public |
| AFAD assembly areas (e-Devlet) around the campus | Off-campus secondary assembly areas | Public |
| AFAD Türkiye Earthquake Hazard Map (PGA) | Hazard attribute of buildings | Public |
| Department course timetables | Basis for CourseSession records (partly artificial) | Public |

Person, check-in and assistance-need records are **artificial**: no real personal data are used in this project.

*Requirements II (W2) will map each FR to the use cases and actors and finalise the ER model.*

---

## References
- İşyerlerinde Acil Durumlar Hakkında Yönetmelik, RG 18.06.2013, No. 28681 (amended RG 01.10.2021, No. 31615).
- 6331 sayılı İş Sağlığı ve Güvenliği Kanunu.
- Hacettepe Üniversitesi İş Sağlığı ve Güvenliği Yönergesi (2025).
- 6698 sayılı Kişisel Verilerin Korunması Kanunu; 7499 sayılı Kanun ile değişiklikler (2024).
- 5378 sayılı Engelliler Hakkında Kanun.
- Türkiye Bina Deprem Yönetmeliği (2018).
- UN SDG indicators 11.5.1, 11.b.2, 4.a.1. https://unstats.un.org/sdgs/indicators/indicators-list/
