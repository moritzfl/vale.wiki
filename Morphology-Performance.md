I did a couple of superficial tests - a more structured approach would be beneficial but for now, here it is:

- Spellchecking runtime is essentially unchanged; differences are negligible.
- Setup costs increase (~50% slower for spelling) and memory usage is roughly 2× higher for spelling as well (it is still small but percentage-wise it is a significant increase).
- Plain substitutions show no meaningful regression; morphology-enabled ones are significantly slower to set up (~25×), as expected.
- Overall tradeoff: higher setup time and memory for added morphology support, without impacting performance of other areas after setup.