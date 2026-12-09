# Iimport { Student } from '../types';

export interface ParentGroup {
  key: string;
  isNamedParent: boolean;
  parentName: string;
  parentPhone: string;
  parentEmail: string;
  students: Student[];
  totalMonthlyFee: number;
}

export interface KnownParentInfo {
  normalizedName: string;
  parentName: string;
  parentPhone: string;
  parentEmail: string;
  childCount: number;
}

/**
 * Normalizes a parent/guardian name for grouping so minor spacing or casing
 * differences still group under the exact same parent/guardian.
 */
export function normalizeParentName(name?: string): string {
  return (name || '').replace(/\s+/g, ' ').trim().toLowerCase();
}

/**
 * Returns the grouping key for a student based on their parent/guardian name.
 * Students with the same parent or guardian name always share the same key.
 * Students without a parent/guardian name stay individual so unrelated students
 * with blank parent fields are never merged together.
 */
export function getParentGroupKey(student: Student): string {
  const norm = normalizeParentName(student.parentName);
  if (norm) return `name:${norm}`;
  return `single:${student.id}`;
}

/**
 * Groups a list of students by normalized parent/guardian name while preserving
 * first-seen order. Within each parent group, students keep their relative order.
 */
export function groupStudentsByParent(students: Student[]): ParentGroup[] {
  const map = new Map<string, ParentGroup>();

  for (const student of students) {
    const norm = normalizeParentName(student.parentName);
    const key = norm ? `name:${norm}` : `single:${student.id}`;
    const existing = map.get(key);

    if (!existing) {
      map.set(key, {
        key,
        isNamedParent: Boolean(norm),
        parentName: (student.parentName || '').replace(/\s+/g, ' ').trim(),
        parentPhone: (student.parentPhone || '').trim(),
        parentEmail: (student.parentEmail || '').trim(),
        students: [student],
        totalMonthlyFee: Number(student.monthlyFee) || 0,
      });
    } else {
      existing.students.push(student);
      existing.totalMonthlyFee += Number(student.monthlyFee) || 0;
      if (!existing.parentPhone && student.parentPhone?.trim()) {
        existing.parentPhone = student.parentPhone.trim();
      }
      if (!existing.parentEmail && student.parentEmail?.trim()) {
        existing.parentEmail = student.parentEmail.trim();
      }
    }
  }

  return Array.from(map.values());
}

/**
 * Builds a lookup from parent key -> all students sharing that parent/guardian name.
 */
export function getParentSiblingsMap(students: Student[]): Map<string, Student[]> {
  const map = new Map<string, Student[]>();
  for (const student of students) {
    const norm = normalizeParentName(student.parentName);
    if (!norm) continue;
    const key = `name:${norm}`;
    const list = map.get(key);
    if (list) {
      list.push(student);
    } else {
      map.set(key, [student]);
    }
  }
  return map;
}

/**
 * Extracts distinct known parents/guardians for autocomplete and quick selection.
 */
export function getKnownParents(students: Student[]): KnownParentInfo[] {
  const map = new Map<string, KnownParentInfo>();
  for (const s of students) {
    const cleanName = (s.parentName || '').replace(/\s+/g, ' ').trim();
    const norm = cleanName.toLowerCase();
    if (!norm) continue;
    const existing = map.get(norm);
    if (!existing) {
      map.set(norm, {
        normalizedName: norm,
        parentName: cleanName,
        parentPhone: (s.parentPhone || '').trim(),
        parentEmail: (s.parentEmail || '').trim(),
        childCount: 1,
      });
    } else {
      existing.childCount += 1;
      if (!existing.parentPhone && s.parentPhone?.trim()) {
        existing.parentPhone = s.parentPhone.trim();
      }
      if (!existing.parentEmail && s.parentEmail?.trim()) {
        existing.parentEmail = s.parentEmail.trim();
      }
    }
  }
  return Array.from(map.values()).sort((a, b) =>
    a.parentName.localeCompare(b.parentName),
  );
}
APP
IAcademyapp
