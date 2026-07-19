def remove_empty_strings(items):
    return [item for item in items if item.strip()]


if __name__ == "__main__":
    words = [
        "Python",
        "",
        "GitHub",
        "   ",
        "Commit",
        "Activity"
    ]

    print("Original list:")
    print(words)

    print("\nCleaned list:")
    print(remove_empty_strings(words))
