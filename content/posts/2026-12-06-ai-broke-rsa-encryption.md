---
title: ai broke rsa encryption
date: 2026-12-06
draft: false
---
For decades, RSA has been one of the foundations of internet security. It helps protect online banking, secure websites, digital signatures, software updates, and sensitive communications. Its strength comes from a mathematical problem that is easy to perform in one direction but extraordinarily difficult to reverse: multiplying two enormous prime numbers is relatively simple, but figuring out which two prime numbers produced the result is another matter entirely. That difficulty is what makes RSA encryption practical and secure.

But artificial intelligence is beginning to change the conversation. Recent advances have demonstrated that AI can assist researchers with complex mathematical problems, improve existing algorithms, write and optimize code, and explore approaches that would take humans considerably longer to investigate. This has raised an important question: could AI eventually make it possible to break encryption that has protected the internet for decades? The concern is no longer purely theoretical. Researchers are already demonstrating that AI can contribute to cryptographic research in ways that were difficult to imagine just a few years ago.

## What exactly is happening with RSA?

Some of the recent headlines have suggested that AI has already broken RSA encryption. That is an exaggeration. As of December 2026, there is no publicly verified demonstration of AI breaking widely deployed RSA-2048 encryption. However, there have been meaningful developments that deserve attention.

One notable example is the use of AI to help factor an RSA-896 number, a 896-bit mathematical challenge. This is a significant research milestone, but it is important to understand the distinction: RSA-896 is much smaller than the 2048-bit keys commonly used in modern systems. The result does not mean that someone's online banking, HTTPS connections, or private communications can suddenly be decrypted. It does show how AI can help researchers work with sophisticated factoring software and classical computing techniques.

Another development involves research into weaknesses in older RSA implementations and signature systems. AI-assisted research has helped investigate ways to forge certain digital signatures without necessarily recovering the private key through traditional factoring. Some of these findings concern legacy 1024-bit RSA or specific implementations, not every system that uses RSA. The distinction matters because a weakness in a particular implementation is not the same as breaking the underlying cryptographic algorithm.

## Why AI changes the equation

Traditionally, cryptographic research required highly specialized mathematicians, computer scientists, and enormous computing resources. AI introduces a new tool into that process. Advanced models can help researchers examine mathematical relationships, suggest possible approaches, translate algorithms into working code, identify weaknesses, and test ideas much faster.

AI does not magically eliminate the mathematical difficulty of factoring enormous numbers. Instead, it can help people make better use of available computing power and discover techniques that might otherwise remain unexplored. The combination of human expertise, AI-assisted research, and increasingly powerful hardware is what makes these developments interesting.

The bigger concern is that the pace of discovery could accelerate. A technique that once required years of specialized research might be explored much more quickly with AI assistance. Even if today's systems remain secure, organizations cannot assume that the cryptographic standards they rely on will remain safe indefinitely.

## The quantum computing connection

RSA has another well-known long-term threat: quantum computing. A sufficiently powerful, fault-tolerant quantum computer could use Shor's algorithm to factor the large numbers behind RSA encryption far more efficiently than classical computers. That would fundamentally undermine RSA and several other widely used cryptographic systems.

This is why the technology industry has been preparing for what is known as post-quantum cryptography. These are encryption and digital-signature standards designed to withstand attacks from both classical and quantum computers. NIST has already standardized new algorithms, including ML-KEM for key establishment and ML-DSA for digital signatures.

What makes the current AI developments particularly interesting is that they may accelerate the need to transition. Organizations have often treated the quantum threat as something that could arrive years down the road. But if AI continues to improve cryptanalysis, the timeline for reviewing and replacing vulnerable cryptographic systems may become more urgent.

## What organizations should do now

There is no reason for the average internet user to assume that RSA encryption has suddenly stopped working. Modern RSA-2048 systems have not been publicly broken by AI. However, businesses and technology teams should take this opportunity to review their cryptographic infrastructure.

That means identifying where RSA is being used, checking certificate and key sizes, reviewing older systems that may still rely on deprecated 1024-bit keys, and developing a migration plan for post-quantum cryptography. Organizations should also consider the possibility of *harvest now, decrypt later* attacks, where adversaries collect encrypted information today with the hope of decrypting it in the future.

The transition will not happen overnight. Cryptography is deeply embedded in operating systems, applications, cloud platforms, network devices, identity systems, and hardware. Replacing it requires careful testing and coordination. Still, the sooner organizations understand their dependencies, the better prepared they will be.

## The bottom line

AI has not publicly broken modern RSA encryption, but it is changing how cryptographic research is conducted. The recent results involving older RSA keys, factoring challenges, and signature weaknesses are reminders that today's security assumptions deserve continuous examination.

The real story may not be that RSA is already broken. It is that the tools used to challenge cryptography are becoming more capable, and the time available to prepare may be getting shorter. AI and quantum computing are two different technologies, but both are pushing the security industry toward the same conclusion: we should not wait until today's encryption becomes vulnerable before preparing for what comes next.