from Bio import SeqIO

def gc_content(sequence):
    sequence = sequence.upper()
    gc = sequence.count("G") + sequence.count("C")
    return (gc / len(sequence)) * 100 if len(sequence) > 0 else 0

print("Sequence Analysis Report")
print("=" * 50)

for record in SeqIO.parse("sample.fasta", "fasta"):
    seq = str(record.seq)

    print(f"\nSequence ID : {record.id}")
    print(f"Length      : {len(seq)} bp")
    print(f"GC Content  : {gc_content(seq):.2f}%")

    print("Composition:")
    print(f"A : {seq.count('A')}")
    print(f"T : {seq.count('T')}")
    print(f"G : {seq.count('G')}")
    print(f"C : {seq.count('C')}")

print("\nAnalysis Completed Successfully!")