THIRD-PARTY NOTICES
===================

CraftPilot incorporates or adapts code from the following third-party works.
None of it is uploaded anywhere, and none of it is modified upstream.

1. FFXIV_PaissaHouse (zhudotexe/FFXIV_PaissaHouse)
   Copyright (c) 2021 Andrew Zhu
   License: MIT (full text below)
   Home: https://github.com/zhudotexe/FFXIV_PaissaHouse

   Used for:
   - the HousingWardInfo packet parsing layout (ward list: 60 plots of
     price/flags/appeals/owner, trailer with purchase type and tenant type),
     adapted into a pure, testable reader in
     src/CraftPilot.Core/Housing/HousingSweepPacket.cs;
   - the ward sweep flow (city aetheryte -> "Residential District Aethernet"
     -> "Go to Specified Ward (Review Tabs)" -> HousingSelectBlock with the
     HousingSelectBlock ward-selection callback), informing
     src/CraftPilot/Game/HousingSweepReader.cs and the sweep state machine in
     src/CraftPilot/Runner.HousingSweep.cs.

   No code is contributed upstream, no PaissaDB upload path is implemented,
   and the PaissaHouse README's explicit position is respected: sweeps read
   data only; they never automate a purchase or lottery entry.

   The wire layout, addon names, callback ids and signature below are NOT
   verified against this game version; every live assumption is treated as a
   guess and fail-closed until supervised validation.

   MIT License

   Copyright (c) 2021 Andrew Zhu

   Permission is hereby granted, free of charge, to any person obtaining a copy
   of this software and associated documentation files (the "Software"), to deal
   in the Software without restriction, including without limitation the rights
   to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
   copies of the Software, and to permit persons to whom the Software is
   furnished to do so, subject to the following conditions:

   The above copyright notice and this permission notice shall be included in all
   copies or substantial portions of the Software.

   THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
   IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
   FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
   AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
   LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
   OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
   SOFTWARE.
