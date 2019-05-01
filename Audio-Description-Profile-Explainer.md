# Audio Description Profile of TTML2 (ADPT) Explained
Last update: 2019-05-01

## What’s all this then?

Audio descriptions are a spoken audio description of the visual scenes in videos, intended for audience members who cannot see the image adequately. They are also known as video descriptions.

ADPT is a document format for the exchange of audio description scripts and audio mixing instructions, supporting the workflow from scripting to audio mixing. Until now there has been no open standard format that supports the requirements for that workflow; rather there have been proprietary exchange formats for scripting and voicing tools and open formats for the distribution of audio description.

The functional requirements of the workflow that need to be supported are included in the specification; in summary they are:
* timed opportunities for voicing a description are identified, usually when overlapping the programme audio is acceptable, for example when there is no dialogue;
* a script is written to describe the scene at each opportunity;
* an audio rendering of the script is generated, for example by recording actor speaking the words, or by using text to speech synthesis;
* timed audio mixing instructions are added to direct the presentation device, for example to allow the recorded audio to be panned to a particular horizontal position, or to allow the main programme audio to be reduced to allow the audio description to be understood more easily;
* the audio description is mixed with the programme audio and presented, or the text is presented in another accessible medium, such as using a Braille display.

Additionally, this specification is intended to support both business to business exchange and distribution to consumers, and to allow for carriage in other wrappers as applicable.

The approach taken is to create a profile of [TTML2](https://www.w3.org/TR/ttml2/), which already supports the core timed text authoring, exchange and distribution use cases, and includes audio rendering and mixing syntax and semantics, added since the previous version, TTML1. The result can be presented using existing web technologies such as Text Track Cues, Web Audio and SSML, or using screen readers. Where audio mixing is performed by the user agent, the user agent can in principle offer customisation options such as varying the relative volume of descriptions compared to main programme audio.

## Goals
The W3C [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/) currently describe the general requirements for described video, but no user agent supports them all directly; those requirements are either met by plug-ins or by providing alternate versions of the video or audio media with pre-mixed audio description. At the authoring end of the chain, the lack of open exchange formats locks contributors into proprietary systems and hinders the development of a marketplace of tools and services.

The development and implementation of this specification can therefore help vision-impaired people who need audio descriptions, both by providing an interchange format that can be implemented by polyfills or user agents directly, _and_ by lowering the economic and technical barriers to creating accessible content for them.

## Non-goals

### APIs
This specification does not define any APIs, and does not intend to. Any APIs needed may be defined in other specifications later, or indeed may already exist, for example Text Track Cues, Web Audio etc.

### Existing distribution formats
This specification is not expected to replace existing distribution formats that are already adopted widely, for example the DVB specification in [ETSI TS 101 154 (PDF)](https://www.etsi.org/deliver/etsi_ts/101100_101199/101154/02.05.01_60/ts_101154v020501p.pdf), nor the existing specifications that assist with the broadcast playout of such services, for example [BBC Research & Development White Paper 198](https://www.bbc.co.uk/rd/publications/whitepaper198). However it can be used upstream of those to direct the audio mixing on the server side prior to onward distribution either as "receiver mix" or "broadcaster mix".

### Other web specifications
Some client-based implementations such as the BBC's prototype [Adhere](https://bbc.github.io/Adhere/) use Text Track Cues, Web Audio and Web Speech to present the audio description. To some extent all of those may need to be improved either in specification or in implementation to support this use case fully, though enough implementation work has been done to allow it to work. The specification does not attempt to resolve those problems directly, but may provide a useful driver for doing so. 

For example the synchronisation accuracy of Text Track Cues is specified to allow events to be handled up to 250ms later than the intended time; implementations that approach that latency are likely to generate noticeably out-of-sync audio. 

Another example is the Web Speech API, which, while potentially useful, and widely implemented to varying levels of realism, is not yet being pushed towards an open standard for example as a W3C Recommendation. The Web Audio API is on the Rec track, however implementations vary.

#### Voices
There is currently no open standard for the exchange of voices used for text to speech synthesis: with analogy to text presentation, there's no such thing as the equivalent of a font for audio-based rendering of text. This means that voice identification cannot be provided with any hope of interoperability at this time; therefore no "voice" identifier is included in the file format or in TTML2, since such an identifier could not be dereferenced to some presentation resource by a user agent.

If in the future a way to identify and exchange voices arises, the syntactic structure of TTML2 is likely to be able to support them with a simple addition, analogous to specifying the font family.

### Maximum concurrency
One tradeoff that is likely to be needed at least at first is to restrict the number of active audio descriptions playing at any moment to a maximum of one. This simplifies implementation significantly, both in terms of code complexity and playback resources. It restricts the applicability of this specification to other related use cases such as object-based audio, where multiple simultaneous audio resources need to be mixed in real time.

Assuming that user agent implementation and presentation resources allow in the future, if there is a use case for doing so, the maximum concurrency could be increased by a change to the specification.

### SMPTE timecode
The basis of timing will initially be _media_ time only, i.e. some continuous monotonic timeline established by the video. This will impose new working practices amongst authors in the broadcast industry who are used to working with SMPTE timecode, i.e. a unique time label present on each video frame, usually incrementing by one frame per frame, but permitting discontinuities and often beginning some time away from zero. Using such timecode can provide a benefit of reducing the number of changes needed at authoring time in the case that the video is edited, however experience with subtitles has shown that the use of timecode in this way also introduces a variety of other problems, including additional implementation complexity but also a greater chance of authoring errors leading to misaligned times, for a variety of reasons. We plan to begin without smpte timecode support and address any strong requirement for adding it if such a requirement is clearly presented.

### Live contribution
This specification makes no statement about the provision of live audio descriptions, i.e. those scripted and voiced in real time alongside some media, usually for a live event; some organisations do indeed provide live audio descriptions. Any extension to TTML to support live contribution is expected to work for this profile as well as others such as those intended for subtitles and captions.

___

## Getting started / example code
Provide a terse example for the most common use case of the feature. If you need to show how to get the feature set up (initialized, or using permissions, etc.), include that too
[here]

## Key scenarios
Next, discuss the key scenarios which move beyond the most canonical example, showing how they are addressed using example code:

### Scenario 1
Outline the scenario, then provide:
[sample code that demonstrates the feature]

### Scenario 2
Outline the scenario, then provide:
[sample code that demonstrates the feature]
…

## Detailed design discussion

### Tricky design choice #1
Talk through the tradeoffs in coming to the specific design point you want to make, hopefully:
[illustrated with example code]
…

### Tricky design choice N
…

## Considered alternatives
One of the most important things you can do in your design process is to catalog the set of roads not taken. As you iterate on your design, you may find that major choices in your approach or API style will be revisited and enumerating the full space of alternatives can help you apply one (or more) of them later, may serve as a “graveyard” for u-turns in your design, and can give reviewers and potential users confidence that you’ve got your ducks in a row.

## References & acknowledgements
Your design will change and be informed by many people; acknowledge them in an ongoing way! It helps build community and, as we only get by through the contributions of many, is only fair.
