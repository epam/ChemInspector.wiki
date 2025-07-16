This page contains information of Data Model used in Inspecto to describe chemical structures.

# Molecule


```mermaid
classDiagram
    %% ───────────────────── Enumerations ─────────────────────
    class RawKetType {
        <<enumeration>>
        MOLECULE = "molecule"
        MONOMER = "monomer"
        MONOMER_TEMPLATE = "monomerTemplate"
    }

    class Charge {
        <<enumeration>>
        POSITIVE = 1
        NEGATIVE = -1
    }

    class BOND_TYPES {
        <<enumeration>>
        SINGLE = 1
        DOUBLE = 2
        TRIPLE = 3
        AROMATIC = 4
    }

    %% ───────────────────── Core Entities ─────────────────────
    class Molecule {
        - _graphView: Graph
        - _molId: string
        - _atoms: Atom[]
        - _bonds: Bond[]
        - _sgroups: SGroup[]
        + atoms(): Atom[]
        + bonds(): Bond[]
        + sgroups(): SGroup[]
        + getBondsIndex(bond: Bond): number
        + getGroupIndex(group: SGroup): number
        + filterBondsByType(bondType: BOND_TYPES): Bond[]
        + getAdjacentBonds(bond: Bond): Bond[]
    }

    class Graph {
        - _vertices: Object
        - getKey(vertex: Atom): string
        + addVertex(vertex: Atom): void
        + addEdge(fromVertex: Atom, toVertex: Atom, edge: Bond): void
        + getAdjacentVertex(vertex: Atom): Atom[]
    }

    class Atom {
        - _label: string
        - _location: Location
        - _charge: Charge
        - _stereolabel: string
        - _isotope: number
        + get x(): number
        + get y(): number
        + get z(): number
        + toString(): string
        + get label(): string
        + get vector(): number[]
        + get stereoLabel(): string
        + changePosition(x: number, y?: number, z?: number)
    }

    class Bond {
        - _type: BOND_TYPES
        - _atoms: Atom[]
        - _atomsIndexes: number[]
        - _stereo: number
        + get from(): Atom
        + get to(): Atom
        + get bondType(): BOND_TYPES
        + getLength(): number
        + get atomsIndexes(): number[]
        + toString(): string
        + get stereo(): number
        + deleteStereo(): void
    }

    class Location {
        - _x: number
        - _y: number
        - _z: number
        + get x(): number
        + get y(): number
        + get z(): number
        + toString(): string
    }

    class SGroup {
        - _atoms: number[]
        - _name: string
        - _id: number
        - _attachmentPoints: AttachmentPoint[]
    }

    class KetcherNode {
        - _id: string
        - type: RawKetType
        + id(): string
        + type(): RawKetType
    }

    %% ───────────────────── Relationships ─────────────────────
    Molecule "1" *-- "1" Graph
    Molecule "1" *-- "*" Atom
    Molecule "1" *-- "*" Bond
    Molecule "1" *-- "*" SGroup

    Atom   "1" *-- "1" Location
    Atom         --> Charge
    Bond         --> BOND_TYPES
    KetcherNode  --> RawKetType

    Molecule <|-- KetcherNode

```

# Monomer

```mermaid
classDiagram
%% === Page 2: Monomer ===================================================
class RawKetType {
  <<enumeration>>
  MOLECULE = "molecule"
  MONOMER  = "monomer"
  MONOMER_TEMPLATE = "monomerTemplate"
}

class Charge {
  <<enumeration>>
  POSITIVE = 1
  NEGATIVE = -1
}

class BOND_TYPES {
  <<enumeration>>
  SIGNLE  = 1
  DOUBLE  = 2
  TRIPLE  = 3
  AROMATIC = 4
}

class KetcherNode {
  - _id: string
  - type: RawKetType
  + id(): string
  + type(): RawKetType
}

class Monomer {
  - _monomerId: string
  - _position: Location
  - _monomerTemplate: MonomerTemplate
  + get templateId(): string
}

class MonomerTemplate {
  - _monomerTemplateId: string
  - _atoms: Atom
  - _bonds: Bond
  - _graphView: Graph
  + get templateId(): string
}

class Graph {
  - _vertices: string
  + addVertex(vertex: Atom): void
  + addEdge(fromVertex: Atom, toVertex: Atom, edge: Bond): void
  + getAdjacentVertex(vertex: Atom): Array<Bond>
}

class Atom {
  - _label: string
  - _location: Location
  - _charge: Charge
  + get x(): number
  + get y(): number
  + get z(): number
  + toString(): string
  + get label(): string
  + get vector(): string
  + changePosition(x: number, y?: number, z?: number)
}

class Bond {
  - _type: BOND_TYPES
  - _from: Atom
  - _to: Atom
  - _atomsIndexes: string
  + get from(): Atom
  + get to(): Atom
  + get bondType(): BOND_TYPES
  + getLength(): number
  + get atomsIndexes(): string
  + toString(): string
}

class Location {
  - _x: number
  - _y: number
  - _z: number
  + get x(): number
  + get y(): number
  + get z(): number
  + toString(): string
}

%% ------------ Relationships (Monomer page)
KetcherNode    <|-- Monomer
KetcherNode    <|-- MonomerTemplate
Monomer        *--  MonomerTemplate : 1
Monomer        *--  Location        : 1
MonomerTemplate *-- Atom            : *
MonomerTemplate *-- Bond            : *
Atom           *--  Location        : 1

```
