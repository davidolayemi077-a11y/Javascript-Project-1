# Javascript-Project-1
checkpoint

function bitwiseAND(a, b) {
  return a & b;
}

function bitwiseOR(a, b) {
  return a | b;
}

function bitwiseXOR(a, b) {
  return a ^ b;
}

// Examples
console.log(bitwiseAND(7, 12)); // 4
console.log(bitwiseOR(7, 12));  // 15
console.log(bitwiseXOR(7, 12)); // 11

function redundant(str) {
  return function() {
    return str;
  };
}

// Examples
const f1 = redundant("apple");
console.log(f1()); // "apple"

const f2 = redundant("pear");
console.log(f2()); // "pear"

const f3 = redundant("");
console.log(f3()); // ""


function getNotesDistribution(students) {
  return students
    .flatMap(student => student.notes) // collect all notes
    .filter(note => note >= 1 && note <= 5) // keep valid notes
    .reduce((acc, note) => {
      acc[note] = (acc[note] || 0) + 1;
      return acc;
    }, {});
}

// Example
console.log(
  getNotesDistribution([
    {
      name: "Steve",
      notes: [5, 5, 3, -1, 6]
    },
    {
      name: "John",
      notes: [3, 2, 5, 0, -3]
    }
  ])
);
