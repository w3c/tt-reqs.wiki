# Audio Description Profile of TTML2 (ADPT) Explained
Last update: 2019-05-01

## What’s all this then?

Audio descriptions are a spoken audio description of the visual scenes in videos, intended for audience members who cannot see the image adequately. They are also known as video descriptions.

[ADPT](https://w3c.github.io/adpt/) is a document format for the exchange of audio description scripts and audio mixing instructions, supporting the workflow from scripting to audio mixing. Until now there has been no open standard format that supports the requirements for that workflow; rather there have been proprietary exchange formats for scripting and voicing tools and open formats for the distribution of audio description.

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

## Getting started / example code

The following example shows an audio description script, with times and text, before any audio has been added.

```xml
<tt>
  <body>
    <div begin="10s" end="13s">
      <p>
        <span>A woman climbs into a small sailing boat.</span>
      </p>
    </div>
    <div begin="18s" end="20s">
      <p>
        <span>The woman pulls the tiller and the boat turns.</span>
      </p>
    </div>
  </body>
</tt>
```

## Key scenarios

### Referencing pre-recorded audio

References to audio recordings of the voiced words can be added:

```xml
...
    <div begin="10s" end="13s">
      <p>
        <span>
          <audio src="clip1.wav"/>
          A woman climbs into a small sailing boat.</span>
      </p>
    </div>
...
```

### Referencing just a snippet of pre-recorded audio

If the audio recording is long and just a snippet needs to be played, that can be done using `clipBegin` and `clipEnd`. If we just want to play the part of the audio from file from 5s to 8s it would look like:

```xml
...
    <div begin="10s" end="13s">
      <p>
        <span>
          <audio src="long_audio.wav" clipBegin="5s" clipEnd="8s"/>
          A woman climbs into a small sailing boat.</span>
      </p>
    </div>
...
```

### Triggering text to speech synthesis

Or audio attributes can be added to trigger the text to be spoken:

```xml
...
    <div begin="18s" end="20s">
      <p>
        <span tta:speak="normal">
          The woman pulls the tiller and the boat turns.</span>
      </p>
    </div>
...
```

### Adjusting the audio mix

The gain of "received" audio can be changed before mixing in the audio played from inside the `span`, smoothly animating the value on the way in and returning it on the way out:

```xml
...
    <div begin="25s" end="28s">
      <p>
        <animate begin="0.0s" end="0.3s" tta:gain="1;0.39"/>
        <animate begin="2.7s" end="3s" tta:gain="0.39;1"/>
        <span begin="0.3s" end="2.7s">
          <audio src="clip3.wav"/>
          The sails billow in the wind.</span>
      </p>
    </div>
...
```

In the above example, the `div` element's `begin` time becomes the "syncbase" for its child, so the times on the `animate` and `span` elements are relative to 25s here. The first `animate` element drops the `gain` from 1 to 0.39 over 0.3s, and the second one raises it back in the final 0.3s of this description. Then the `span` is timed to begin only after the first audio dip has finished.


## Detailed design discussion

### Audio mixing - how to route audio between elements

When specifying how audio gets routed through the DOM generated by the document, we had to think quite hard about the flow. If we want to reduce the programme audio level and then mix in some additional audio, we don't want the reduction in loudness to apply after the signals have been mixed, for example. This area is not at first intuitive.

The best analogy we could come up with is a style attribute like background colour, where setting the gain is like setting the opacity. If you have a tree with a region containing a div containing a p containing a span, and they all set a different background colour, then each element's background drawing area modifies the background drawn behind by its parent element, or whatever is the background to the region. In a visual presentation, each pixel value is defined first by the action of the leaf node in the DOM, which may kindly accept some input from its parent, and so forth back "up" the tree. By analogy then, we feed the programme audio in to the root of the tree, and it propagates down towards the leaves, with each element that participates in audio mixing making its own local modifications.

This design allows us to process the active tree at each moment during the presentation and construct a web audio graph:

![Graph showing flow of audio into content elements from parent towards children](https://github.com/w3c/adpt/raw/master/Web%20Audio%20Graph.png)

As always, there's an exception: how do we insert audio at any point in the tree? We decided to make an exception for `audio` children, which act as _inputs_ to their parent elements. This is necessary because of the 1:many relationship between a parent and its children. If we ever want to allow the mixing in of multiple audio resources at a single point in the tree, this is the only option available.

Another exception is that, in general, we only want the programme audio to make its way to the master bus through one route, otherwise its volume will be increased by duplication and addition. However this is actually an authoring decision; if multiple audio leaf nodes are active simultaneously and this behaviour is unwanted, then the document author should actively mute all but one of the paths.

The key point is that, however unintuitive it may at first seem to some readers, this design does allow for a deterministic audio graph to be constructed.

These considerations apply to audio in TTML2 in general; for this profile, at least at first, we only need a single active audio leaf node, so the ability to route the programme audio into multiple outputs does not apply.

## Considered alternatives

### Adopting an existing proprietary specification or starting from somewhere else

Adoption of an existing proprietary format would require contribution of IPR from a vendor and would likely cause argument about which system should be preferred. In any case none of the proprietary standards lends itself to the purpose, since they usually are opaque or binary formats.

We preferred to start with TTML2 because, as an existing Recommendation, it contains all the features needed. Creating a small profile is easier and less work than a whole new specification. It does of course still require some degree of elaboration. 

One potential alternative might have been to start with a different format altogether, such as WebVTT. Whilst the simplicity of that format appears well suited to the use case at first, it does not contain any syntax that could support audio mixing, and does include voice identifiers which cannot be interoperably implemented. We rejected this because the need for a custom parser (rather than being XML based) adds a layer of complexity in implementation and business to business exchange, validation etc and because it has not reached the same level of maturity. The inability to carry XML metadata in WebVTT is also unfriendly in business to business exchanges.


## References & acknowledgements
This specification and its implementation depends on the prior work of many people! We should acknowledge everyone who helped put together: Text Track Cues, TTML2, Web Audio, Web Speech and XML at the very least, including members of the HTML Working Group, the Timed Text Working Group, the Web Audio Working Group and the XML Working Group.