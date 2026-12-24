<!-- file date: 2026-12-24 · committed before publication -->

📌 Scoring a 4,000-item batch with CatBoost in Go looked simple on the surface. Under the hood one Predict call crossed the cgo boundary 20,008 times before tree evaluation even started.

🧠 I read the 600 lines of the standard Go wrapper. A Go loop pushed row pointers into C one by one, ran thousands of C.CString mallocs (even for empty rows with zero categorical features), kept Go pointers in C heap memory and read thread-local C++ errors in a second cgo call after Go could move the goroutine to another OS thread. Feature getters had a defer trap too

var ptr *C.size_t
defer C.free(unsafe.Pointer(ptr))

Arguments in defer evaluate right away, scheduling free(NULL) and leaking the C++ buffer.

💡 Official c_api.h already had flat and hashed-category APIs. So I wrote a zero-dependency driver from scratch at github.com/catboost-go/catboost-go (Apache-2.0)
- 1 cgocall per batch and 0 allocs/op via PredictFlat, 2x faster on 150 to 4,000 docs, bit-exact
- runtime dlopen via sync.Once, same-thread error capture, fuzzing and GOEXPERIMENT=cgocheck2 -race

If you run CatBoost in Go, give it a spin. Feedback and issues are welcome.

#golang #catboost #cgo #machinelearning #highload

---

Gemini Banana prompt:

Wide 16:9 landscape 2D cartoon technical illustration, clean dark outlines, warm soft beige studio background, expressive cute light-blue Go gopher mascot (rounded body, two little front teeth, round eyes), LinkedIn-professional tech comic style. Keep text labels FEW, LARGE, and SPELLED PERFECTLY. Left side: a stressed tiny turnstile gate labeled "cgocall x 20,008" jammed with scattered tiny boxes labeled "C.CString", plus a leaky bucket dripping glowing drops labeled "free(NULL)". Right side: the cheerful blue Go gopher smoothly sliding one clean flat conveyor tray labeled "PredictFlat []float32" across a wide sturdy steel bridge labeled "1 cgocall · 0 allocs" straight into a neat green decision-tree machine labeled "CatBoost C++", with a pinned note above reading "2x faster · bit-exact" and a green checkmark. Small neat handwritten signature "ggranj" in the bottom-right corner. No extra watermarks or cluttered tiny text.
