The desync checklist is printed by the top-level function `checklist_t::print()` in [utils/checklist.cc](https://github.com/jamespetts/simutrans-extended/blob/master/utils/checklist.cc).

Its parameters are the `buffer` that it will print to (of type `cbuffer_t`) and the `entity` that it concerns, which I suspect is either `client` or `server`, but not certain.